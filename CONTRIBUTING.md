# Contributing to Zigapagos

Thanks for looking. This is a solo-maintained, pre-1.0 project, so the most
useful thing this document can do is stop you losing an afternoon to something
that is a property of the build rather than a bug in your patch. There are two
such traps and they are both in "Build and test" below — read that section even
if you skip the rest.

## Scope: what belongs here and what belongs upstream

Zigapagos is a **permanent fork** of an existing Zig static-site generator, and
the fork exists because of a design disagreement, not neglect: upstream is
deliberately JavaScript-free, and this project embraces a minimal TSX toolchain
(Bun, a Preact-compatible `@z/runtime`) to get islands and client-routed SPAs.
See the README's Acknowledgements for the upstream project and `docs/ROADMAP.md`
for the sync policy (release tags only, never upstream main).

The practical consequence for a contributor:

- **Fork-owned surface — bring it here.** `src/islands/`, `src/spa.zig`,
  `src/cli/dev.zig`, `src/cli/reload.zig`, `src/cli/watcher*.zig`,
  `src/cli/migrate*.zig`, `src/cli/init_from_astro.zig`, all of `runtime/`, and
  the `build/` wiring for those.
- **Inherited core — consider upstream first.** The SuperHTML/SuperMD templating
  and content pipeline, the Ziggy frontmatter layer, the site graph. A fix there
  helps far more people upstream and comes back to us at the next release-tag
  sync. That is a routing preference, not a prohibition: fix the file that is
  actually wrong, inherited or not, and say so in the commit message. What is
  never acceptable is a generator, shim or wrapper added purely to keep a diff
  out of an inherited file — the syncs are infrequent and reviewed by hand, so
  that trade pays daily complexity for a rare manual merge.

## Prerequisites

`mise.toml` pins the toolchain and is the single source of truth:

```
zig = "0.17.1"
bun = "1.4.5"
ruby = "4.0.9"
```

```sh
mise install          # or install those versions yourself (ruby: Rails importer only)
```

This repo tracks **released** Zig, not nightlies — `build.zig.zon` sets
`.minimum_zig_version = "0.17.1"`. If `zig` resolves to some other version the
build fails at *configure* time with a wall of dependency errors mentioning
changed standard-library APIs. They look like real defects and
are pure version skew, so check `zig version` before believing them. Do not add a
repo-level `.tool-versions`: a second pin beside `mise.toml` can silently drift.

CI runs pull requests on ubuntu, where it also cross-compiles for x86_64-windows.
macOS runs only on pushes to `main`, nightly and on manual dispatch.
A native Windows runner and Windows release archives remain separate work.
`zigapagos version` reports the manifest version and a separate Git commit,
matching ZigBase. Release CI passes `-Dcommit=<sha>` and validates the tag against
`build.zig.zon` with `scripts/assert-version.sh` before building.

## Build and test

```sh
zig build                                      # → zig-out/bin/zigapagos
cd runtime && bun install --frozen-lockfile     # ONCE per fresh clone/worktree
```

**Trap 1: `zig build test` does not run the unit tests.** It builds the
three-root snapshot fixtures and diffs them. The Zig unit tests live in **twenty
separate steps**, and this is the command you actually want:

```sh
zig build test-islands test-props test-migrate test-sidecar test-init \
  test-release test-debug test-spa test-assets test-e2e test-dev \
  test-doctor test-slugs test-validate test-explain test-diag \
  test-summary test-images test-sitemap test-rails
```

**Trap 2: a fresh clone or git worktree needs `bun install` in `runtime/` before
anything Bun-dependent.** Without it `bun test` reports every file as failing
(including `ENOENT resolving 'typescript'`) and an
`examples/tsx-site` build dies in the SPA-runtime step. Both look like code
breakage and are neither.

```sh
cd runtime && bun test              # complete TypeScript suite (847 tests / 66 files)
cd runtime && bun test src/router   # one file — the filter is a PATH substring
```

### Running a single Zig test

You can't, not with a flag. Each `test-*` step is already a *filtered slice* of
one test binary, and in Zig 0.17 `filters` is a **compile-time** option (handed
to the compiler as `--test-filter`) declared per step in `build/tests.zig`. There
is no runtime equivalent. So either run the narrowest suite step that covers your
test, or temporarily narrow that step's `filters` in `build/tests.zig` while you
iterate — and revert it before you push.

### `-Dsingle-threaded` is a real gate

```sh
zig build check                    # compile exe + all test binaries, run nothing
zig build check -Dsingle-threaded  # the gate
```

Single-threaded paths are comptime-pruned from the default build, so `check
-Dsingle-threaded` compiles the exe *and every test binary* to catch rot in
test-only code. A test that reaches `std.Thread.spawn` is a hard `@compileError`
there, and a runtime `return error.SkipZigTest` does **not** help — Zig analyses
the whole function body regardless of runtime control flow. Prune the branch at
comptime instead: `if (comptime !builtin.single_threaded) …`.

## The local gate, before you open a PR

CI runs all of this on a pull request, and more (listed below); running it locally
is much faster than round-tripping a red build. In order of how quickly it fails:

```sh
# 1. cheap text gates (no toolchain needed)
bash tests/branding.test.sh                       # the branding gate's own self-tests
bash tests/branding.sh                            # no stray upstream-name references
bash tests/confidentiality.sh                     # no references to the author's private project
bash scripts/check-allocator-contracts.test.sh    # the gate's own self-tests
bash scripts/check-allocator-contracts.sh         # allocator-contract gate, NO_SLOP.md §2.2a
bash scripts/assemble-changelog.test.sh           # changelog assembler self-tests

# 2. formatting — gated with no exceptions
git ls-files -z '*.zig' | xargs -0 -r zig fmt --check

# 3. Zig
zig build                                         # the binary that step 4 runs
zig build test                                    # snapshot diff
zig build check -Dsingle-threaded
zig build check -Dhighlight=false                 # no syntax/tree-sitter imports or warnings
zig build check -Dtarget=x86_64-windows           # POSIX-only code fails here
zig build test-islands test-props test-migrate test-sidecar test-init \
  test-release test-debug test-spa test-assets test-e2e test-dev \
  test-doctor test-slugs test-validate test-explain test-diag \
  test-summary test-images test-sitemap test-rails
zig build api-check                               # if contract/ or apigen.ts changed
zig build rails-check                             # if src/cli/rails/ types or the Rails schemas changed

# 4. TypeScript + shell e2e
(cd runtime && bun install --frozen-lockfile && bun test)
failed=0
for s in tests/*/*.sh; do bash "$s" || { echo "FAIL $s"; failed=1; }; done
[ "$failed" -eq 0 ] # hermetic; preserve failures from every script
```

CI runs these on every pull request too. Run the ones your change can reach, after
the `zig build` above:

```sh
# if you changed runtime/sidecar/rails/ (needs Ruby)
ruby runtime/sidecar/rails/version_check.rb
failed=0
for t in runtime/sidecar/rails/test/*.rb; do ruby "$t" || { echo "FAIL $t"; failed=1; }; done
[ "$failed" -eq 0 ]

# if you changed site/, a doc it mirrors, runtime/, or what the generator emits
failed=0 # build.sh comes first: it builds the site that the others read
for t in build docs-mirror links js-budget; do
  bash "site/test/$t.sh" || { echo "FAIL $t"; failed=1; }
done
[ "$failed" -eq 0 ]

# if you changed examples/tsx-site/, runtime/, or island or SPA rendering
failed=0
for t in ssr parity parity-bundle rebundle props_check doctor \
  spa spa_flags spa_guards spa_nested; do
  bash "examples/tsx-site/test/$t.sh" || { echo "FAIL $t"; failed=1; }
done
[ "$failed" -eq 0 ]
```

The rest is normally left to CI, mainly the Chrome smokes, the nginx release
rehearsal, and two rendering tests repeated on highlight-off and single-threaded
binaries. `.github/workflows/ci.yml` is the complete list.

Notes on the ones with sharp edges:

- **The formatting file list comes from `git ls-files`, not a directory walk.**
  `zig-pkg/` and `examples/tsx-site/zig-pkg/` are **gitignored** trees of
  materialized third-party dependencies, so a path-based `zig fmt` invocation
  passes on a clean checkout and then starts failing on vendored source the
  moment a build populates them. Never reformat those. Also note `zig fmt`
  rewrites hand-column-aligned literals to one element per line; that is the
  canonical formatter's call — take it.
- **The shell e2e are hermetic but not free.** `tests/dev/*` boot real servers
  against a stub `zigbase` and need `bun` on `PATH`. **Most scripts run
  `zig-out/bin/zigapagos` and build it only when it is missing**, and neither
  `zig build test` nor `check` updates it. Run `zig build` after every Zig change,
  including when you revert a fix to see its test fail; otherwise you test the old
  binary. Three `tests/migrate/rails*.sh` scripts reuse `rails_manifest_validate` the
  same way; `zig build rails-manifest-validate` rebuilds it. A new
  `tests/<area>/*.sh` is picked up by CI's glob automatically. `tests/branding.sh`,
  `tests/branding.test.sh` and `tests/confidentiality.sh` deliberately sit at the
  `tests/` top level, outside that glob, because CI runs them early as cheap
  gates — which means those three are named in `ci.yml` and a fourth would have
  to be too. CI splits most of these scripts over two runners by measured time. If
  CI warns that your script has no shard weight (it took 7 seconds or more), add its
  CI seconds to `MEASURED_SECONDS` in `.github/scripts/e2e-rest-shards.py` and run
  `bash tests/meta/e2e-rest-shards.sh`; that self-test pins the existing weights, so
  update both when you refresh one.
- **The branding gate has an inline opt-out.** `<!-- branding-ok: why -->`
  sanctions the upstream project's name on that line and
  `<!-- branding-ok:begin why -->` / `<!-- branding-ok:end -->` sanctions a
  block, for the cases where naming it literally is the accurate thing to do
  (the fork-point tag is named after it). The reason is required, an unbalanced
  block fails, and a marker that exempts nothing fails as stale, so it cannot
  quietly become a file allowlist.
- **Check exit codes, not output.** Every gate here is an exit-code check, and
  two shell facts each yield a *plausible wrong answer* rather than an error:
  `cmd | tail` reports `tail`'s status, not `cmd`'s (and `${PIPESTATUS[0]}`
  expands empty under zsh); and zsh does not word-split unquoted `$VAR`, so
  `for f in $FILES` iterates once over the whole string.

### Building the sites in this repository

`zig build` builds the `zigapagos` binary, never a website. `bash site/build.sh`
(the marketing site) and `bash examples/tsx-site/build.sh` (the TSX example) run
that binary. Both use `ZIGAPAGOS_BIN` when it is set, otherwise
`zig-out/bin/zigapagos`, which they compile only if it is missing: run `zig build`
first after a Zig change. Both also export `ZIGAPAGOS_RUNTIME_DIR=<repo>/runtime`,
where the sidecar, the bundlers and the runtime slicers come from; without it a
`--spa` entry can be prerendered but not bundled.

## The code-quality bar

**[`NO_SLOP.md`](NO_SLOP.md) is the standard every Zig change is reviewed
against.** Read it before requesting review. It is a distillation of the
idiomatic-Zig bar — explicit allocators, no swallowed errors, precise error sets,
no hidden control flow, correctness reasoned past "the tests are green".

Its load-bearing section is **§2.2a, allocator ownership.** Every
allocator-taking function must be exactly one of four contracts, and must say
which:

1. **Self-freeing** (the default) — `fn f(alloc, …) ![]u8`. Frees all scratch;
   exactly one allocation escapes, the return value. Correct under *any*
   allocator.
2. **Owned-result** — `fn f(alloc, …) !Result` with `Result.deinit(alloc)`. The
   result owns an internal graph; the caller deinits.
3. **Caller-buffer** — `fn f(buf: []u8, …)`. Allocates nothing. Preferred when
   the output is bounded by its input.
4. **Arena-scoped** — `fn f(arena: RenderArena, …) !T`, using the marker type in
   `src/islands/render_arena.zig`. `RenderArena` is deliberately *not* an
   `Allocator` and its production constructor takes the concrete
   `*std.heap.ArenaAllocator`, so a GPA cannot flow in by accident and the
   *compiler* checks it rather than a parameter name. This contract must be
   earned: interlinked graph, freeing individually would be pointless
   pointer-chasing, genuinely pass-scoped lifetime — plus a written
   justification. "It is currently written that way" is not one.

The bug this exists to catch is a function that allocates scratch and never frees
it: correct under a caller's arena, a leak under anything else. A plain
`std.mem.Allocator` parameter merely *named* `arena` is a smell in itself.

Two mechanical consequences for tests:

- **New tests use raw `std.testing.allocator`.** Wrapping it in an
  `ArenaAllocator` turns Zig's leak detector *off* for that test — the arena
  frees everything at `deinit`, so a missing `defer free` can never be observed.
- If a signature demands contract 4, `RenderArena.forTest(std.testing.allocator)`
  satisfies the type while keeping leak detection **on**. Reach for that first.
  `scripts/check-allocator-contracts.sh` fails on any new arena-wrapped
  testing-allocator site until it is listed with a justification in
  `scripts/allocator-allowlist.txt`; a row there is the fallback for code that
  genuinely cannot run on a GPA (a `*Leaky` parse graph with no `deinit`), not
  the default. Swapping the arena for another non-detecting allocator is not a
  fix — it hides the site from the scanner and restores no detection.

### Regression tests must be verified to fail without the fix

Write the test, run it against the *unfixed* code, watch it fail, then apply the
fix. A regression test that was never observed red pins nothing, and saying so in
the PR body ("reverting the one-line change in `pass.zig` fails this test with
…") is the evidence that it does.

## Changelog: add a fragment, never edit `CHANGELOG.md`

If your change is worth recording, add **one small file** to
[`changelog.d/`](changelog.d/) rather than editing `CHANGELOG.md`:

```markdown
<!-- changelog.d/spa-guard-cascade.md -->
### Fixed

- A route guard on a nested scope no longer runs twice on a soft navigation.
```

The filename is `changelog.d/<slug>.md`, kebab-case, usually the branch name, and
unique enough not to collide with another open PR. The body is one or more
`### <Section>` headings with bullets under them; one fragment may populate
several sections, and the recognized names (`Added`, `Changed`, `Deprecated`,
`Removed`, `Fixed`, `Security`, `Known limitations`, `Internal`) with guidance on
choosing between them are in [`changelog.d/README.md`](changelog.d/README.md).

**Why the indirection.** Fragments exist so parallel PRs never conflict on
`CHANGELOG.md`. Two branches each adding their own file merge cleanly; two
branches each appending a bullet to a shared `## [Unreleased]` block collide on
the same lines, and one of them gets rebased by hand for no engineering reason.
This project routinely has several branches open at once, so that cost is real
and recurring. That is also why `## [Unreleased]` in `CHANGELOG.md` is a
*pointer* at `changelog.d/` and not somewhere to write.

At release, `scripts/assemble-changelog.sh` aggregates every fragment's bullets
per section into one `## [<version>] - <date>` block, inserts it, fixes the
compare links at the foot of the file, and `git rm`s the fragments it consumed.
Two things follow from that:

- **Do not run the assembler in a feature PR.** Adding your fragment is the whole
  job; the release PR runs it once — *before* the `v*` tag is pushed, since the
  release workflow checks the tagged commit's `CHANGELOG.md` for that version's
  section and fails the run in seconds if it is missing.
- **The heading it emits is an interface, not a style choice.**
  `scripts/extract-release-notes.sh` finds a section by matching `## [<version>]`
  at the start of a line and slices through to the next `## `, and the `v*`
  release workflow uses the result as the GitHub release body. Malformed, it
  fails nothing and silently ships empty or run-on release notes — which is why
  `scripts/assemble-changelog.test.sh` pins the exact format (and why that
  self-test also runs in CI, via `tests/changelog/assemble.sh`).

Not every change needs a fragment. The decision rule: would someone *building a
site* with Zigapagos notice? Then a user-facing section. Only a contributor
notices (build/CI, test infra, a refactor)? Then `### Internal`. Nobody needs it
recorded? Then no fragment — git history is enough.

## Commits and pull requests

- **One concern per branch**, one feature per PR. Never push to `main`,
  force-push, or merge.
- **Commit messages explain the defect and the reasoning, not just the change.**
  The history here is dense on purpose — several commits cite audit IDs
  (`AUD-*`, `AUDF-*`) and issue numbers, and code comments carry the *why*. Match
  that. A conventional-commit-ish prefix (`fix(area):`, `feat(area):`) is used
  widely but the body matters more than the prefix.
- **Fill in the PR template** (`.github/pull_request_template.md`). It is not
  ceremony: it has a required **docs-and-examples sync** section, because stale
  docs ship wrong guidance. If you changed behaviour, defaults, fields, CLI flags
  or env vars, the matching `docs/*.md`, `examples/tsx-site/` and — where it
  exercises the surface — `site/` come with the change, in the same PR.
- **Say what you ran.** List the gates you executed and their result; "CI will
  tell us" is not a verification step.
- The behaviour each subsystem is *supposed* to have is specified in
  `docs/islands.md`, `docs/spa.md`, `docs/cross-tier-codegen.md`,
  `docs/observability.md` and `docs/migration/*.md`. `docs/migration/` is written
  as a deterministic mapping spec so an agent can complete an Astro port
  unattended — read it before touching the importer, and update it with any
  change to the mapping.

## Where things are

`AGENTS.md` at the repo root is the orientation document — pass ordering in
`src/root.zig`, the render seam, the Zig 0.17 module-root constraint that decides
where files may live, the repo conventions, and which document to read before which
change. It is written for AI assistants (`CLAUDE.md` only imports it), but it is a
useful map for a human too.

## Reporting bugs and vulnerabilities

Bugs: use the issue templates. Security: **do not** open a public issue — see
[`SECURITY.md`](SECURITY.md).

## Licence and conduct

Contributions are accepted under the MIT licence in [`LICENSE`](LICENSE), which
retains the upstream copyright. Participation is governed by
[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
