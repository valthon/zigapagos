### Changed

- Update Preact to 11.3.0, preact-render-to-string to 6.8.4, Bun types to 1.4.5, and Node types to 26.6.12, with compatible transitive updates (including ws 8.23.3). Refresh all four consumer lockfiles.
- Pin Bun 1.4.5 across development, CI, the installer, and the npm toolchain expectation.
- Update the styling example to Tailwind and its CLI 4.3.5.

### Internal

- Update the Zeit (0.10.0, da336369) and Flow Syntax (cca484e5) Zig packages and move the published-release smoke workflow to actions/checkout v7. TypeScript stays at 6.0.3 because 7.x still ships no compiler API.
