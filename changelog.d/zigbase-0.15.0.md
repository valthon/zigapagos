### Changed

- The prebuilt ZigBase pin is v0.15.0 (was v0.14.0) for `dev`, `e2e`, the installer and the npm package.
- **Breaking (ZigBase 0.15.0):** an `updateRule` must now hold on the stored record as well as on the updated one. Rules that let a caller claim a record, hand it over or reopen it by looking only at the new values now refuse the request with 404. [Access rules on update](docs/building-apps.md#access-rules-on-update) has the replacements; which rule lets a caller claim a record depends on how a missing owner is stored.

### Security

- ZigBase before 0.15.0 lets a request take over records it has no access to, because an update rule was checked only on the updated record ([release notes](https://github.com/valthon/zigbase/releases/tag/v0.15.0)). Upgrading Zigapagos replaces only the ZigBase that `dev` and `e2e` obtain for themselves: also upgrade a deployed ZigBase, a custom backend's ZigBase dependency, and any older `zigbase` on `PATH`, which is used in preference to the pinned release. If you added `@zigbase/server` to your own project, as the "zigbase binary not found" message of 0.6.0 suggested, that copy stays at 0.14.0 and `npm run` and `npx` use it first: run `npm i -D @zigbase/server@0.15.0`.
