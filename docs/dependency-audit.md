# Dependency audits

## ZigBase 0.15.0 — 2026-12-27

The prebuilt ZigBase pin moved from v0.14.0 to v0.15.0 in the CLI, the installer
and the derived npm range. Every earlier release checks an update rule only on the
updated record, so a request can take over records it has no access to. The
`serve` flags, `schema apply` and the release asset names used here are unchanged.
See [access rules on update](building-apps.md#access-rules-on-update).

## December refresh — 2026-12-17

Checked the npm registry, upstream Git heads, the Zig, Bun and Ruby release
lines, and every GitHub Action's major tags. Earlier sections are historical.

| Dependency | Selected version | Result |
| --- | --- | --- |
| Preact | 11.3.0 | Updated from 11.2.0 (fixes only: keyed reorders, cleanup ordering, compat types) |
| `preact-render-to-string` | 6.8.4 | Updated from 6.8.2 |
| `@types/bun` / `bun-types` | 1.4.5 | Updated from 1.4.4 |
| `@types/node` | 26.6.12 | Updated from 26.6.6; `undici-types` stays 8.9.0 |
| Happy DOM / registrator | 21.0.4 | Already latest |
| Bun | 1.4.5 | Updated from 1.4.4 in mise, CI, installer and npm expectation |
| Tailwind / CLI (styling example) | 4.3.5 | Updated from 4.3.3 |
| Zeit | `da336369d4e0` | Updated from `ed64c36035fe`; 0.10.0 release, requires Zig 0.17.1 |
| Flow Syntax | `cca484e5ecce` | Updated from `641e1942c997`; build-only and serialization changes |
| `actions/checkout` (smoke-published) | v7 | Was the only workflow still on v6 |

Held back:

- TypeScript stays at 6.0.3. 7.0.2 is npm `latest` but still has no JavaScript
  compiler API, which the slicer and hot transform need; 7.1 is only a release
  candidate. The Dependabot exclusion and starter pin are unchanged.
- Zig 0.17.1, Ruby 4.0.9 and ZigBase v0.14.0 are already the newest releases.
  Scripty, Tracy, MIME, Wuffs, SuperHTML, Ziggy and SuperMD already pin their
  upstream heads; libwebp 1.6.0 is the newest tag. translate-c and the Xcode
  frameworks are on hosts this audit could not reach, so they were not rechecked.
- All other GitHub Actions already use their newest major tags.
- Rails migration fixture Gemfiles model historical input projects and were left
  unchanged.

All four Bun lockfiles were regenerated from scratch with Bun 1.4.5 and compared
with the base locks: no downgrades and no overrides. The styling example's
Tailwind 4.3.5 tree moves `@parcel/watcher` to 2.6.0 and `lightningcss` to 1.33.0
and drops `micromatch` and its helpers; those are Tailwind's own exact pins.

## Zig 0.17.1 migration — 2026-11-20

The compiler port landed separately from the pending upstream tag sync. ZigBase
is pinned to v0.14.0, the first release built on Zig 0.17.1. Ziggy is pinned to 0.3.0 at 7fc62a53; config, frontmatter and SuperMD share
the same module and new document syntax.
The selected Zig package pins below now describe this port. Earlier npm audit
results retain their original dates and measurements.

## Preact 11 migration — 2026-11-07

Upgraded Preact from 10.29.8 to 11.2.0, the npm `latest` release checked on
November 7. Dependabot PR #246 proposed 11.0.2 and failed because both the
compatibility bridge and browser entry re-exported the removed `SuspenseList`.
Those exports are removed; `Suspense` remains supported. The bridge also exposes
Preact 11's `use` and `useEffectEvent` APIs.

Removing the exports alone exposed three lifecycle regressions: a pending guard
could redirect after unmount, a viewport prefetch observer stayed registered,
and a removed view could still save reload state. Preact 11 defers passive-effect
cleanup until after paint. Mount-owned subscriptions now use layout cleanup,
and pending guards and lazy route loads check a synchronously cleared mounted
ref. Router setup and guard execution stay in passive effects, so redirect
aliases do not run guards twice and a first guard still runs after descendants'
effects.

All four Bun lockfiles resolve Preact 11.2.0. The string renderer remains at
6.8.2, satisfying Preact 11.2's `>=6.7.0` peer requirement. No other resolved
package versions changed. Historical audits below describe their original pins.

Validation: every Linux verification step of the CI workflows passed locally in a
clean checkout of an earlier revision of this migration, and so did its nine GitHub
CI checks. Those steps cover the text gates, all Zig and Rails suites, the Bun
runtime suite, the site build and budgets, all shell e2e shards, the Chrome browser
lane, and the nginx + Chrome release rehearsal. Runtime typecheck and dependency
gate, all four frozen installs, and structural and bundle parity also passed there.
The final revision differs from that one only in router code, tests, and
documentation; the branding and confidentiality gates, the Bun runtime suite, and
the typecheck passed on it. The router unmount regressions and compatibility-export
assertions were verified to fail without their fixes. The macOS nightly lane was
not run.

## Runtime and toolchain follow-up — 2026-11-01

Updated the dependency versions in PR #245 after checking the npm registry,
upstream releases, and existing Dependabot PRs. Earlier audits below are
historical snapshots.

| Dependency | Selected version |
| --- | --- |
| `preact-render-to-string` | 6.8.2 |
| `happy-dom` / `@happy-dom/global-registrator` | 21.0.4 |
| `@types/bun` / `bun-types` | 1.4.4 |
| `@types/node` | 26.6.6 |
| Bun | 1.4.4 |
| Ruby | 4.0.9 |
| `jdx/mise-action` | v5 (current release 5.2.5) |

Happy DOM 21.0.4 fixes the ESM compiler injection identified by
[GHSA-834v-8h66-3h79](https://github.com/advisories/GHSA-834v-8h66-3h79).
Its v21 defaults disable external CSS and iframe loading; no loading opt-ins
were added to the runtime's test harness. mise-action v5's default 24-hour
minimum release age applies to mise itself; the repository's tool versions
remain explicitly pinned.

The consumer build exposed separate Preact instances when a local `file:`
runtime package was materialized under the site's `node_modules`. SSR now
binds runtime targets to the sidecar's own tree while preserving custom
non-runtime aliases. Regression tests copy the runtime and Preact packages
into a separate site and render a hooked Router with and without a React
bridge; both fail before the resolver change and pass after it.

Regenerated all four Bun lockfiles using Bun 1.4.4 so the site, TSX example,
and styling example resolve the same runtime dependencies. Compatible
transitive updates include `@types/ws` 8.18.2 and `ws` 8.22.1. No resolved
package versions were downgraded and no package overrides were added.

Retained Preact 10.29.8: the Preact 11 update in PR #241 fails when the compat
bridge re-exports the removed `SuspenseList`. TypeScript stays at 6.0.3
because the slicer and hot transform require its compiler API. Zig was retained at that audit; the separate 0.17.1 migration is recorded above. Tailwind/CLI 4.3.3 are current. The Rails migration fixtures
continue to model historical input projects; their Gemfile lock versions
were not upgraded.

## npm follow-up — 2026-09-19

Queried the public npm registry for all nine direct registry dependencies and
all 86 distinct registry packages in the four Bun lockfiles. This follow-up
covers npm packages only. The September 12 audit below is a historical snapshot;
its version tables and three-lockfile inventory do not describe the current tree.

- `@happy-dom/global-registrator` and `happy-dom` are already at the latest
  stable release, **20.14.5**. The older update proposed by PR #217 is already
  superseded. No Happy DOM version change is needed.
- Raised the runtime development requirement for `@types/node` from
  `^26.5.1` to **`^26.6.2`**. Runtime, site, and TSX-example locks now resolve
  26.6.2; the styling example already resolved it. Refreshed the linked runtime
  manifest records in all consumer locks. `undici-types` remains **8.9.0**,
  satisfying Node types' `~8.9.0` range; 8.10.2 is outside that range.
- Preact 10.29.8, its string renderer 6.7.0, Bun types 1.4.2, and Tailwind/CLI
  4.3.3 are current stable releases. The vendor demo package is local source.
- Retained TypeScript **6.0.3**, including the generated application starter
  pin. Rechecked the published 7.0.2 tarball: its package-root export provides
  only `version` and `versionMajorMinor`, with neither `createSourceFile` nor
  `ScriptTarget`. Its separate unstable APIs are not drop-in replacements for
  the compiler API used by the runtime slicer and hot transform.
- Retained Tailwind's exact transitive pins for `@parcel/watcher` 2.5.1 and
  `lightningcss` 1.32.0, including their platform packages. Newer versions exist,
  but changing them requires an upstream release or a separately justified
  override. Newer majors of `magic-string`, `node-addon-api`, `picomatch`,
  `@emnapi/wasi-threads`, `entities`, and `whatwg-mimetype` (and its types) also
  fall outside their owning packages' declared ranges. No overrides were added.

Regenerated all four locks with Bun 1.4.2 and fresh registry metadata. Compared
every resolved package version with the corresponding base lock at `60f7273`:
**no downgrades**, removals, or unrelated resolved-version changes.

Validation: all four frozen installs, native Zig build, runtime typecheck and
dependency gate, 771 runtime tests, 28 npm packaging tests, and npm toolchain
consistency passed. Fresh application starter install/typecheck/release/dev and
Chrome storage/error/navigation journeys passed. Styling compile/typecheck,
strict output doctor, and Chrome checks at 320px/1280px passed, as did marketing
and TSX example builds. Branding, confidentiality, and whitespace checks passed.

## Historical full dependency audit — 2026-09-12

Checked registry versions, upstream Git revisions, toolchain releases, and
GitHub Actions release tags. PR #217 was used only to identify the minimum
registrator update (20.12.0); its patch was not applied.

## Runtime and tools

| Dependency | Selected version | Result |
| --- | --- | --- |
| `@happy-dom/global-registrator` | 20.14.5 | Updated from 20.11.6; includes #217's update |
| `happy-dom` | 20.14.5 | Updated manifest and lockfiles together |
| `@types/bun` / `bun-types` | 1.4.2 | Updated from 1.4.0 |
| `@types/node` | 26.5.1 | Explicit runtime tooling requirement; shared by all three lockfiles |
| Bun | 1.4.2 | Updated from 1.3.14 in mise, CI, installer, and documentation |
| Ruby | 4.0.6 | Updated from 3.4.10; Rails analysis uses bundled Prism |
| Preact | 10.29.8 | Current stable release; 11 is a prerelease |
| `preact-render-to-string` | 6.7.0 | Current stable release |
| TypeScript | 6.0.3 | Latest compatible 6.x release; see below |
| Zig | 0.17.1 | Released compiler selected by the November toolchain port |
| ZigBase | 0.14.0 | Prebuilt CLI/install pin; built on Zig 0.17.1 |

All three Bun lockfiles were resolved using Bun 1.4.2. The site and example
lockfiles were regenerated so their `file:` runtime dependency records carry
the new tooling requirements. This also updates transitive `ws` to 8.21.3.

Newer transitive majors of `entities` and `whatwg-mimetype` (including its
types) fall outside Happy DOM's declared ranges and were not forced through
overrides. Node and Undici types are aligned across all three lockfiles:

| Lockfile | `@types/node` | `undici-types` | Node types' Undici requirement |
| --- | --- | --- | --- |
| `runtime/bun.lock` | 26.5.1 | 8.9.0 | `~8.9.0` |
| `site/bun.lock` | 26.5.1 | 8.9.0 | `~8.9.0` |
| `examples/tsx-site/bun.lock` | 26.5.1 | 8.9.0 | `~8.9.0` |

The runtime explicitly requires `@types/node@^26.5.1` as a development
dependency. Its Node APIs are used throughout the build tooling; declaring
the requirement also prevents fresh consumer lockfiles from selecting the
registry's older `latest` tag (22.20.2). Version 26.5.1 is the highest stable
published Node types version checked and is tagged for TypeScript 6.0.
It upgrades runtime's original 26.0.1 and the consumers' original 26.2.0.
Undici types 8.9.0 follows its `~8.9.0` requirement; 8.10.2 is outside that
range. Every resolved npm package was compared with its corresponding base
lockfile, with no version downgrades remaining.

TypeScript 7.0.2's package root exports only `version` and `versionMajorMinor`,
verified from its published tarball. The runtime slicer and hot transform use
the JavaScript compiler API, including `createSourceFile`. Retain the existing
6.x requirement and Dependabot exclusion until those consumers are migrated.

## Zig packages

The full revisions and content hashes are in `build.zig.zon`. Upstream
development heads are not automatically compatible with released Zig.

| Package | Selected revision | Result |
| --- | --- | --- |
| Scripty | `48006feaa0d7` | Zig 0.17-compatible upstream pin |
| Tracy | `67d2d89e3510` | Already at upstream HEAD |
| MIME | `a2ed0cba3b14` | Already at upstream HEAD |
| Wuffs | `b410781f4469` | Build-time translate-c package |
| Xcode frameworks | `8a1cfb373587` | SDK headers for macOS translation |
| SuperHTML | `b00f3d25e7e8` | 0.7.1; Zig 0.17-compatible |
| Zeit | `ed64c36035fe` | Zig 0.17-compatible upstream pin |
| Flow Syntax | `641e1942c997` | Main branch; Zig 0.17-compatible |
| Ziggy | `7fc62a537ba3` | 0.3.0; shared config/frontmatter/SuperMD module |
| SuperMD | `d294f18f05b9` | Required API adaptations only |
| translate-c | `cfac21f3199b` | Official `zig-0.17.x` package |
| libwebp | 1.6.0 | Current stable release tag |

Transitive Zig pins remain owned by their upstream package manifests and were
resolved with `zig build --fetch=all`; no vendored source was edited.

## CI and fixtures

The existing moving major tags already cover the latest releases checked:
checkout 7.0.1, cache 6.1.0, upload-artifact 7.0.1, download-artifact 8.0.1,
setup-node 7.0.0, configure-pages 6.0.0, upload-pages-artifact 5.0.0,
deploy-pages 5.0.1, and mise-action 4.3.0.

Playwright and Chrome intentionally follow their current channels in CI.
Migration fixture Gemfiles and lockfiles describe historical input projects;
they are not installed application dependencies and were left intact.

## Validation

Native build, snapshots, single-threaded check, all Zig unit steps, runtime
tests, typecheck, and allocator contracts were rerun on base `8204568`.

- Native Zig build, unchanged snapshots, and `check -Dsingle-threaded` passed.
- All 20 Zig unit-suite steps passed: 3,535 test executions (some suites overlap).
- Bun: 758 runtime tests, typecheck, dependency gate, and 28 npm packaging tests passed.
- Frozen installs succeeded in runtime, site, and example trees.
- Marketing site and TSX example builds passed, including props checks.
- Chrome passed island interaction/slot hydration and all four SPA runtime
  hydration checks (public, admin, fallback, compat).
- Rails migration, presentation, parity, legacy-assets, and code highlighting
  integration checks passed with Ruby 4.0.6 and Bun 1.4.2.
- The aarch64 macOS executable cross-compiled and linked with the new SDK.
  The broader cross-target `check` was stopped after several minutes in the
  host props-test compile; that command passed an aarch64 target to its Ziggy
  dependency while keeping the test root native. Native props tests passed.
  No macOS runtime tests were executed on this Linux host.
- Formatting, installer pins/syntax, documentation, CI package pins, branding,
  confidentiality, allocator contracts, and diff-whitespace checks passed.

After aligning Node types, frozen installs, runtime tests, typecheck, npm
packaging tests, and both site builds were rerun successfully.
