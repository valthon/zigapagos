# Working on Zigapagos

Zigapagos is a static-site generator in Zig, plus a Bun/TypeScript runtime for islands and
client-routed SPAs. It is a permanent fork; `docs/ROADMAP.md` "Fork policy" covers upstream syncs.

## Git and GitHub

- **`gh` defaults to the `upstream` remote, which is another project's repository.** Always pass
  `--repo valthon/zigapagos` to `gh pr create` and every other `gh` command that accepts it. If
  `gh pr edit` fails with a Projects-classic GraphQL error, use REST:
  `gh api -X PATCH repos/valthon/zigapagos/pulls/N -f body=…`.
- Never push to `main`, force-push, or merge.
- Commit messages explain the defect and the reasoning, not just the change; several fixes cite
  audit IDs (`AUD-*`, `AUDF-*`) and issue numbers, and code comments carry the *why*. Match that
  density.
- Regression tests must be verified to **fail without the fix**: that is the only way to know they
  pin anything.
- **Before committing for a PR or opening one**, read `CONTRIBUTING.md` from "The local gate" on: the
  gates to run, the changelog fragment (add `changelog.d/<slug>.md`, never edit `CHANGELOG.md`), and the
  required docs sync.

## Toolchain

`mise.toml` is the single source of truth for the Zig, Bun and Ruby versions. Do not add a
repo-level `.tool-versions`: a second pin can silently drift. Check `zig version` and
`bun --version` against it before diagnosing a build error: version skew fails at configure time
and looks like broken dependencies. If they differ, prefix commands with `mise exec --`.

**A fresh worktree needs `cd runtime && bun install --frozen-lockfile` once** before anything that
uses Bun, including some Zig tests. Without it, failures such as `ENOENT resolving 'typescript'`
look like code breakage and are not.

## Commands

```sh
zig build                          # builds zig-out/bin/zigapagos, never a website
zig build test                     # SNAPSHOT tests only, not the unit tests
zig build test-islands             # one unit suite; `zig build --help` lists every test-* step
zig build check                    # compile exe + all test binaries, run nothing
zig build check -Dsingle-threaded  # required gate
zig build check -Dhighlight=false  # required gate: build without syntax highlighting
zig build check -Dtarget=x86_64-windows            # required gate
zig build api-check rails-check    # generated contract/ files match their sources
cd runtime && bun test src/router  # one TypeScript file (PATH substring); no filter runs all
bash tests/spa/prerender-order.sh  # one shell e2e script
bash scripts/check-allocator-contracts.sh          # allocator-contract gate
git ls-files -z '*.zig' | xargs -0 -r zig fmt --check   # formatting gate, no exceptions
```

- `CONTRIBUTING.md` "The local gate" has the command for all the unit suites, and the other gates.
- **Run `zig build` after every Zig change, and after reverting a fix to see its test fail.** Most
  shell tests and both site builds reuse an existing `zig-out/bin/zigapagos`, which `zig build test`
  and `check` do not update, so without it you test the old binary.
- Format only files from `git ls-files`: `zig-pkg/` is gitignored third-party source. Never reformat
  it.
- A site is built by running the binary: `bash site/build.sh` (marketing site) or
  `bash examples/tsx-site/build.sh`. Each is the one place that declares its site's islands and SPAs.
- There is no flag to run a single Zig test: filters are compile-time, set per step in
  `build/tests.zig`. A new test whose name matches no filter of its step never runs in that step, so
  check the step's `filters` when you add one.
- Under `-Dsingle-threaded`, a test that reaches `std.Thread.spawn` is a compile error, and a
  runtime `return error.SkipZigTest` does not help. Prune the branch at comptime:
  `if (comptime !builtin.single_threaded) …`.
- Every gate is an exit-code check. `cmd | tail` reports `tail`'s status: run unpiped, or write to a
  file and read it. zsh does not word-split an unquoted `$VAR`, so `for f in $FILES` runs once.

## Architecture

```
content/*.smd ──► Zig core (SuperMD/SuperHTML) ──► page HTML ─┐
components/*.island.tsx ──► Bun sidecar (SSR) ────────────────┤──► static site
                            └─► esbuild-style bundle ─────────┘    + import map + one runtime
```

- `src/root.zig` is the build orchestrator, and **its pass order is load-bearing**: config
  validation → content scan → parse → analyze → SPA prerender → page render+emit → props-check gate
  → island manifest (dev) → asset installs. Output is written in place, so the order decides how
  much a failed build destroys. Before you move or add a pass, read the comment above the
  `prerenderAll` call: SPA prerender stays before page render, asset installs stay last, and
  anything moved above the `mode == .memory` and `incremental` early returns needs its own
  `if (build.mode == .disk and !incremental)` guard.
- Render seam: `renderPage` in `src/worker.zig` → `process` in `src/islands/pass.zig`, which
  tokenizes `<island>` elements, renders them through the sidecar and splices them back.
- `src/islands/` island pass, props (Ziggy → JSON), `tsc` props check, Bun subprocess client.
- `src/spa.zig` route skeletons, `_shell.html`, routing manifests, the site-wide `404.html`.
- `src/cli/` commands: `dev.zig` (zigbase-backed dev loop), `watcher.zig` + `watcher/`,
  `reload.zig` (SSE live reload), `zigbase.zig` (locator/downloader), `migrate*.zig`,
  `init_from_astro.zig` and `rails/` (importers).
- `runtime/src/` the **shipped** `@z/runtime` (SPA router, hydration, host bindings). Bugs here
  reach every visitor's browser.
- `runtime/sidecar/` **build-time** SSR. The Zig↔Bun protocol is NDJSON over stdin/stdout.
- `runtime/scripts/` codegen, host-config emitters, runtime slicing, parity harness.
- `build.zig` is a table of contents; the wiring is in `build/*.zig`.

**Module roots:** Zig rejects an import that escapes a module's own directory, and several files
are the root of their own test module (`src/islands/props.zig`, `src/islands/sidecar.zig`,
`src/cli/migrate_detect.zig`, `src/image/tests.zig`, …; see `standalone` in `build/tests.zig`).
Those files, and whatever they import, cannot import upward. That is why `render_arena.zig` lives in
`src/islands/`.

**Fix the file that is actually wrong, inherited or not.** Keeping inherited files close to upstream
is a mild preference. Never add a generator, shim or wrapper whose purpose is to keep a diff out of
upstream code; note the sync cost once in the commit message.

## Read before you start

| When you are about to | Read |
| --- | --- |
| write or review any Zig | `NO_SLOP.md`, the review standard. §2.2a: every allocator-taking function is exactly one of four ownership contracts and says which. In tests use raw `std.testing.allocator`, or `RenderArena.forTest` for an arena-scoped signature; wrapping it in an arena turns leak detection off |
| edit `build.zig` or `build/`, or upgrade Zig | `NO_SLOP.md` §2.7 |
| change island, SPA, asset or image behaviour | its spec: `docs/islands.md`, `docs/spa.md`, `docs/assets.md`, `docs/images.md` |
| change `zigapagos dev` | `docs/dev-server.md` |
| change API codegen, or logging and error reporting | `docs/cross-tier-codegen.md`, `docs/observability.md` |
| change an importer (`migrate`, `init --from-astro`) | `docs/migration/`, a deterministic mapping spec that an unattended agent follows |
| edit `docs/migration/` | the header of `tests/skills/sync.sh`: `skills/*/references/` are generated copies |
| edit other docs, or a page under `site/content/docs/` | `docs/generated-content.md` |
| write `.ziggy` config, frontmatter or island props, or edit `src/schemas/` | `docs/migration/ziggy-0.3.md` (Ziggy 0.3 syntax; older syntax fails) |
| add a shell test, or see a shard-weight warning in CI | `CONTRIBUTING.md` "The local gate", `.github/scripts/e2e-rest-shards.py` |
| see the branding gate fail | the header of `tests/branding.sh`: `branding-ok:` marks a justified mention |
| sync from upstream, or judge platform support | `docs/ROADMAP.md` "Fork policy", "Platform support" |
