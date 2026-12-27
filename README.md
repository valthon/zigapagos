<h1 align="center">🏝️ Zigapagos</h1>

<p align="center">
  <b>Rich interfaces. Simple output.</b><br/>
  HTML, CSS, and TSX. Fast production builds. Static files to deploy.<br/>
  Build directly or with your coding agent. Bring your styles and your backend.
</p>

<p align="center">
  <a href="https://valthon.github.io/zigapagos/">Website</a> ·
  <a href="docs/islands.md">Islands</a> ·
  <a href="docs/spa.md">SPAs</a> ·
  <a href="docs/migration/astro-to-zigapagos.md">Migrate from Astro</a> ·
  <a href="docs/migration/rails-to-zigapagos.md">Migrate from Rails</a>
</p>

---

## What is Zigapagos?

Zigapagos turns pages, interactive components, and client-routed applications
into **static files**. A native core generates HTML; Bun renders and bundles
TSX at build time. Pages without islands need no framework runtime. Add the
interaction your product needs and control when it loads.

Work in familiar web languages: HTML templates, CSS, and Preact-compatible TSX.
Use plain CSS, bring a CSS framework's generated stylesheet, or build on your
own design system. Zigapagos supplies the rendering and build pipeline, without
requiring a visual style or an AI service. Its SuperHTML templates, SuperMD
content, and Ziggy configuration add specific conventions, documented explicitly.

**Build quickly, then deploy the files.** The frontend needs no production Bun
or Node process. Use a compatible static host and your existing API; configure
SPA routing and headers for that host. Pair with **ZigBase** when you want data,
authentication, server-enforced access rules, files, realtime, jobs, and custom
backend logic on the same origin. See [Building applications](docs/building-apps.md).

Direct development and coding agents use the same source, local tools, and
verification commands. Structured diagnostics make the feedback easier to act on.
Here is an interactive component:

```tsx
// components/Counter.island.tsx
import { useState } from "@z/runtime";

export default function Counter({ start = 0 }: { start?: number }) {
  const [n, setN] = useState(start);
  return <button onClick={() => setN(n + 1)}>clicked {n} times</button>;
}
```

At build time each `.island.tsx` is **server-rendered** through a Bun sidecar and
embedded into the page as real HTML. In the browser it **hydrates** on your
terms — `client:load`, `client:idle`, `client:visible`, `client:media`, or
`client:only` — sharing ONE Preact instance across every island via an import
map. Omit the directive for server-only HTML with no island JavaScript.

## Features

- **TSX islands** — Preact-compatible components (`useState`, `useEffect`,
  context, portals, …) via the first-party `@z/runtime`, SSR'd at build time
  and partially hydrated.
- **Native SPAs** — a single `.spa.tsx` (exported `spa` + `routes`) becomes a
  client-routed app: prerendered pages, loading shells, matching hydration,
  soft navigation, route guards, nested layouts. Host-agnostic routing
  manifests (ZigBase / Nginx / Apache) generated for you.
- **Prefetching** — a SPA `<Link>` starts a lazy route's chunk load on hover by
  default (`prefetch="viewport"` and `prefetch={false}` per link), skipped
  under the browser's data-saver signal. On content pages, opt-in
  `.speculation_rules = true` injects declarative Speculation Rules prefetch
  hints — zero runtime JS, inert on browsers without support.
- **View transitions** — `viewTransitions: true` on a SPA wraps soft navigation
  in `document.startViewTransition()`; feature-detected and off by default, so
  without the opt-in or the API navigation stays the instant flip. Content
  pages get the cross-document equivalent with one CSS rule.
- **Build-time image optimization** — `.image_optimize = {}` resamples content
  images into WebP at your configured widths and emits a `<picture>` with a
  full responsive `srcset`/`sizes` and the untouched original as fallback;
  opt-in AVIF through an external `avifenc`-compatible encoder you supply.
  Variants are cached across rebuilds and never upscaled. Off by default —
  see [docs/images.md](docs/images.md).
- **Pagination** — a section index opts in with
  `.pagination = .{ .page_size = 10 }` and is rendered once per window of
  subpages, in a choice of three URL styles; `$page.subpages()` returns the
  current window, so an existing layout loop paginates with no edit.
- **First-class framework migration** — `zigapagos migrate <source>` detects
  Astro, Next.js, Gatsby, Nuxt/Vue, Hugo, Jekyll, Eleventy, Hexo, or Rails and
  writes a source-specific `MIGRATION.md`. `--target <new-site>` assembles a
  minimal project from every safe deterministic transform: React →
  `@z/runtime` islands, Markdown/Ziggy frontmatter, fixed-URL assets, and the
  supported Rails ERB presentation subset.
  The scaffold is valid when converted content has no HTML blocks; preserved
  HTML blocks and inline HTML require manual review under SuperMD; use
  supported directives or `=html` fences for HTML output.
  Rails migrations add versioned discovery and handoff manifests, durable
  operator decisions, ZigBase backend bindings, and generated parity runners;
  unsupported or uncertain behavior remains explicit instead of being guessed.
  The Astro and Rails workflows ship as installable
  [Agent Skills](skills/) in the open `SKILL.md` format.
  Generated targets must be missing or empty; source files are read-only and
  nested targets are rejected. Astro remains the reference path and retains the
  deeper `init --from-astro` scaffold, while `migrate --target` is the uniform
  baseline for every supported adapter.
- **Agent-legible diagnostics** — `--format=json` on `release`, `validate`,
  `doctor` and `explain-code` emits NDJSON with stable `ZP_*` codes, so an
  agent's build → fix → validate loop matches on codes instead of parsing
  prose. `zigapagos init` scaffolds `AGENTS.md` and `CLAUDE.md` into a new
  site.
- **Zero-config dev loop** — `zigapagos dev` rebuilds the site, serves the real
  release tree with the stock ZigBase binary (same-origin API and admin UI, not
  a proxy shim), and live-reloads the browser over SSE. Islands hot-swap with
  their `useState` intact. `dev --background` detaches the loop —
  `dev stop|status|logs|wait` manage it afterward, and a build-aware
  `GET /_zigapagos/status` lets a script poll for its own edit to land — and
  `dev` can background itself in a recognized AI-agent environment. Managed
  ZigBase children stay in the foreground for the dev/e2e lifecycle.
- **Deployable host config** — a release with islands or SPAs also writes a
  hash-strict Content-Security-Policy (CSP3 `style-src-elem` /
  `style-src-attr` split) and a site-wide `Cache-Control` policy beside the
  routing manifests, each in ZigBase, Nginx and Apache form.
- **A real templating stack, no JS required** — SuperHTML layouts and SuperMD
  content with build-time correctness checks, inherited from Zine.
- **Fast native core** — the site graph and content pipeline are Zig; the only
  JS toolchain is Bun, used surgically for TSX.

## Quickstart

**Building a site needs no Zig toolchain.** `zigapagos` is a standalone
executable; nothing in a Zigapagos project is compiled from Zig source.

```sh
curl -fsSL https://valthon.github.io/zigapagos/install.sh | sh

zigapagos init   # scaffold a site
zigapagos dev    # dev loop at http://127.0.0.1:1990
```

That one command installs the `zigapagos` binary, the `@z/runtime` tree it renders
islands and SPAs through, and — only if you don't already have them — Bun and
ZigBase. Everything goes under `~/.local/share/zigapagos` with a launcher in
`~/.local/bin`: no `sudo`, no edits to your shell startup files, and nothing is
written until each download has been verified against the release's published
SHA-256 sums. Re-running installs a new version alongside the old one and
repoints the launcher; to uninstall, remove those two paths.

`| sh -s -- --help` lists the options: `--version` for a specific release,
`--prefix` / `--bin-dir` to move where things go, `--no-bun` / `--no-zigbase` to
leave those to you. It is [one file](install.sh) — read it before you pipe it
anywhere.

Prebuilt releases support x86_64 and arm64 on Linux and macOS, including Apple
Silicon. Each host gets a native binary; neither installer substitutes an
emulated build. Windows needs WSL2.

### From npm

```bash
npx zigapagos init                             # scaffold a content site
npx zigapagos dev                              # dev loop at http://127.0.0.1:1990
npx zigapagos release --output=public --force  # build it
```

The same complete install, if you would rather have it in a project's
`node_modules` than on your machine — this one needs Node.js 18+, which the shell
installer does not. `zigapagos` is an alias for the canonical
[`@zigapagos/cli`](npm/README.md). Either channel covers **everything**: content
sites, the CLI tooling (`init`, `migrate`, `doctor`, `validate`, `explain`),
**islands**, **native SPAs** and `zigapagos dev`. The package ships the
`@z/runtime` sources and the Bun sidecar, and depends on `bun` and
`@zigbase/server`, so `release` discovers your `*.island.tsx` / `*.spa.tsx`
entries and bundles them itself.

### From the releases page

Each release publishes the four per-target archives, a `runtime.tar.xz`, and a
`SHA256SUMS`. The per-target archives contain the **binary alone**: islands and
SPAs additionally need the `@z/runtime` tree out of `runtime.tar.xz`, with
`ZIGAPAGOS_RUNTIME_DIR` pointed at it. Doing that by hand is exactly what
`install.sh` does for you, so this route is for people who want to place the
pieces themselves.
[`docs/runtime-dependencies.md`](docs/runtime-dependencies.md) is the full
account: what each command needs installed, how Bun and ZigBase are obtained, and
what each channel supplies.

To add your first island, see [docs/islands.md](docs/islands.md). A complete
worked example lives in [`examples/tsx-site/`](examples/tsx-site/) — islands,
a SPA slice, SSR + real-browser hydration tests.

## How it works

```
content/*.smd ──► Zig core (SuperMD/SuperHTML) ──► page HTML ─┐
components/*.island.tsx ──► Bun sidecar (SSR) ────────────────┤──► static site
                            └─► esbuild-style bundle ─────────┘    + import map
                                (@z/runtime external)              + one shared runtime
```

One render seam: after a page renders, islands found in it are SSR'd and the
resulting HTML + `data-z-props` are injected, along with a `modulepreload` hint,
an import map, and the shared runtime script. Everything else is ordinary static
generation.

## Status

**0.7.0** uses Zig 0.17.1 for source builds and ZigBase 0.15.0 for dev/e2e.
ZigBase 0.15.0 fixes a hole in access rules on update: upgrade a deployed ZigBase
as well, and check your [update rules](docs/building-apps.md#access-rules-on-update).
Sites from before 0.6.0 must also upgrade their Ziggy config and frontmatter: run
`python3 scripts/upgrade-ziggy.py <site>` from this checkout, then
`zigapagos install-schemas` in the site. Finish the
[manual migration steps](docs/migration/ziggy-0.3.md) and review the
[breaking-change checklist](CHANGELOG.md#060---2026-11-22) before building.

Zigapagos is pre-1.0: APIs may change between minor versions. Only the most
recent release is supported — see
[releases](https://github.com/valthon/zigapagos/releases) for the current one
and [CHANGELOG.md](CHANGELOG.md) for what changed. The islands engine, SPA
support, and the Astro and Rails migration workflows are covered by unit,
shell, and real-browser tests.

## Contributing

Building *Zigapagos itself* is the only thing that needs a Zig toolchain (0.17.1
— we track released Zig, not nightlies). See
[CONTRIBUTING.md](CONTRIBUTING.md) for the setup, the test suites, and the
review standard in [NO_SLOP.md](NO_SLOP.md).

## Acknowledgements

Zigapagos is a permanent fork of [**Zine**](https://zine-ssg.io) by
[Loris Cro](https://kristoff.it) — a fast, elegant, deliberately JavaScript-free
SSG. The Zig core, SuperHTML, SuperMD, and Ziggy are his work and the reason
this project could exist. Zigapagos diverges philosophically (we embrace a
minimal TSX toolchain for interactivity; Zine's whole point is not to), which
is why this is a fork rather than a contribution. The original README is
preserved at [docs/upstream/ZINE-README.md](docs/upstream/ZINE-README.md);
fork point: zine v0.11.2 (`496e42d`).

## License

MIT — see [LICENSE](LICENSE), which retains the upstream Zine copyright.
