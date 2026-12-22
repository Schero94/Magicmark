## [Unreleased]

### Summary

The automated tests also pass on Strapi 5.67.0 with Design System 2.6.0. Checked in the browser on Strapi 5.66.0 with Design System 2.5.0: the bookmarks page, the Content Manager toolbar (Bookmarks, Advanced filters) and the homepage widget work as before. On Strapi 5.66 the "Fields could not be loaded" notice in Advanced filters no longer shows a close button that did nothing (Design System 2.5 renders it only for dismissible notices). The published package does not change.

### Action

Nothing is required.

### Changed

* Development and CI run on Strapi 5.67.0 (`@strapi/strapi`, `@strapi/typescript-utils`) and `@strapi/design-system`/`@strapi/icons` 2.6.0, the versions the Strapi 5.67 admin ships. Among the components, Design System 2.6 only changes the global focus outline, which now skips elements with `data-slot`; the plugin has none. Peer ranges are unchanged.
* Development and CI build and test against Strapi 5.66.0 (`@strapi/strapi`, `@strapi/typescript-utils`; `@strapi/utils` resolves 5.66.0) and `@strapi/design-system` / `@strapi/icons` 2.5.0, the versions the Strapi 5.66 admin ships. Dependabot and the README name 2.5.x. The peer ranges do not change (`@strapi/strapi` ^5.57.0, Design System ^2.0.0).
* Development tooling: `@types/react` 18.3.32, eslint-config-prettier 10.2.0, globals 17.15.0, prettier 3.10.2 and typescript-eslint 8.75.0; the lockfile is refreshed within the existing ranges.
* README and docs name Strapi 5.67.0 as the acceptance host.

### Removed

* Four development-only overrides whose reason is gone: `"zod@4.4.3"` (every `@strapi/*` package pins zod 4.6.7 since 5.64.0), `"@strapi/data-transfer": { "ws" }` (5.66.0 pins ws 8.23.0), `"@strapi/content-manager": { "dompurify" }` (5.66.0 pins dompurify 3.5.0) and `"@microsoft/api-extractor": { "minimatch" }` (api-extractor 7.61.0 depends on minimatch ~11.0.9 and resolves 11.0.12). The test for zod GHSA-mrhx-c7xc-m3w5 now checks the lockfile only. The `tar`, `glob`, `rimraf` and the other `minimatch` overrides stay, because Strapi 5.66.0, nodemon and `@vue/language-core` still pin the affected versions. `npm audit` reports the same findings before and after (0 in production dependencies).

## [4.1.3](https://github.com/Schero94/Magicmark/compare/v4.1.2...v4.1.3) (2026-12-07)


### Bug Fixes

* **deps:** patch dompurify, tar and minimatch advisories (2026-12-07) ([#35](https://github.com/Schero94/Magicmark/issues/35)) ([b72fd18](https://github.com/Schero94/Magicmark/commit/b72fd18037d7837ba38ae5fab3d19d717a71b6cb))


### Security (development dependencies only, no change to the published package)

* `dompurify` 3.4.17 → 3.5.0 inside `@strapi/content-manager` ([GHSA-qm7q-q8h9-jg8q](https://github.com/advisories/GHSA-qm7q-q8h9-jg8q), moderate, and [GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j), high: with `SAFE_FOR_TEMPLATES: true`, sanitized output can turn back into a `{{…}}` template expression when it is parsed again; fixed in 3.5.0). Scoped override `"@strapi/content-manager": { "dompurify": "^3.5.0" }`: `@strapi/content-manager` pins 3.4.17 exactly, and the newest release (5.65.0) still does. Its Wysiwyg sanitizer does not set `SAFE_FOR_TEMPLATES`, so the vulnerable path was not reachable. Remove the override once `@strapi/content-manager` depends on dompurify 3.5.0 or newer.
* `tar` 7.5.22 → 7.5.24 inside `@strapi/data-transfer` and `@strapi/cloud-cli` ([GHSA-ph3c-p786-j4rp](https://github.com/advisories/GHSA-ph3c-p786-j4rp), high: a PAX `size=Infinity` header passes validation; fixed in 7.5.24). Scoped overrides `"@strapi/data-transfer": { "tar": "^7.5.24" }` and `"@strapi/cloud-cli": { "tar": "^7.5.24" }`: both pin 7.5.22 exactly, including in 5.65.0. Remove them once Strapi depends on tar 7.5.24 or newer.
* `minimatch` 11.0.8 and 11.0.9 → 11.0.10 ([GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w), low: a `__proto__` key in the options can poison the shared matcher cache; fixed in 11.0.10). The copies under `eslint` were updated by a lockfile refresh, and the existing scoped overrides for `@strapi/cloud-cli`, `nodemon`, `@microsoft/api-extractor` and `@vue/language-core` now require `^11.0.10`.
* Not fixable here: seven further `tar` advisories (GHSA-p96f-8xj2-g85p, GHSA-rgjp-p5j7-w36x, GHSA-jmj2-9c5q-vw73, GHSA-3wwj-8j6r-q339, GHSA-4pf9-5fpx-xmr6, GHSA-6wwr-g865-f46r, GHSA-98v3-7xjr-fg83) are fixed only in tar 8. tar 8.1.4 still breaks `@strapi/data-transfer`: its backup import passes `new tar.Parser()` to `stream.pipeline()`, which tar 8 no longer supports (`ERR_INVALID_ARG_TYPE`, checked 2026-12-07). tar is only used by the development Strapi's import, export and Cloud CLI and by the `npm` CLI bundled in the release tooling. This plugin never reads tar archives. These alerts are dismissed until Strapi moves to tar 8.

## [4.1.2](https://github.com/Schero94/Magicmark/compare/v4.1.1...v4.1.2) (2026-12-01)


### Bug Fixes

* **deps:** raise runtime dependency floors and ship the 2026-12-01 security fixes ([#33](https://github.com/Schero94/Magicmark/issues/33)) ([cfe351e](https://github.com/Schero94/Magicmark/commit/cfe351e4682bd4bccad48c351b2c1722028d4b83))


Release type: patch (`fix(deps)`).

### Changed

* No dependency range changes: the floors of all runtime dependencies (`qs` ^6.17.1, `zod` ^4.6.7) already are the versions CI tests, and `@strapi/utils` stays at ^5.57.0, the `@strapi/strapi` peer floor, because it has to resolve to the host's copy. `peerDependencies` unchanged.

### Security

* **Ships with this release.** No runtime dependency of Magicmark had an advisory. This release publishes the notes below, so app owners know which updates to run in their own lockfile.
* **Reaches your Strapi app only through its own lockfile.** These packages come from Strapi itself, not from a range this plugin sets, so a new plugin version cannot move them:
  * `cross-spawn` ≥ 7.1.0 (critical, Windows only): `@strapi/utils` → `execa@5.1.1` → `cross-spawn ^7.0.3` already allows the fix. Run `npm update cross-spawn` in the app.
  * `ws` ≥ 8.23.0 in the Strapi transfer CLI: `@strapi/data-transfer` (a dependency of `@strapi/strapi`) pins `ws` 8.21.2 exactly, up to 5.64.0, so `npm update ws` does not reach it. The app can add the same scoped override as this repository, `"overrides": { "@strapi/data-transfer": { "ws": "^8.23.0" } }`, to its own `package.json` until Strapi raises the pin.
  * `glob` and `minimatch` pinned by `@strapi/core`, `@strapi/admin` and `@strapi/cloud-cli`: the same applies. The scoped `overrides` below can be copied into the app's `package.json`.
  npm reads `overrides` only in the root project, so the overrides in this repository fix its own development tree and never reach an app that installs the plugin.
* **Development and CI only** (no effect on an install): `terser` (build tooling), the `minimatch` copies in the build tooling of `@strapi/sdk-plugin`, and the `npm` CLI bundled in semantic-release.

Details per advisory:

* `cross-spawn` 7.0.6 → 7.1.2 by lockfile refresh ([GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), critical: command injection on Windows when spawning batch files; fixed in 7.1.0). Paths: `@strapi/utils` → `execa@5.1.1` → `cross-spawn`, plus eslint, semantic-release and `@strapi/sdk-plugin` (development only). The plugin does not pin `cross-spawn`: `execa`'s range `^7.0.3` already allows 7.1.x, so a Strapi app picks up the fix from its own lockfile with `npm update cross-spawn`.
* `glob` 13.0.6 → 14.0.7 ([GHSA-qxr8-q827-836c](https://github.com/advisories/GHSA-qxr8-q827-836c), moderate: `ignore` patterns lack the `braceExpandMax` limit; affected 13.0.5 to 14.0.5, fixed only in 14.0.6, with no fixed 13.x). Two scoped `overrides` in `package.json`, both for the development Strapi used by build and tests:
  * `"@strapi/core": { "glob": "^14.0.7" }`: `@strapi/core` 5.63.0 pins `glob` 13.0.6 exactly, and the newest release (5.64.0) still pins 13.0.7. `@strapi/core` only calls `glob(pattern, { cwd })` in its file loader, with the patterns `*/*.*(js|json)`, `**/content-types/**/schema.json` and `**/strapi-server.js`; glob 13.0.6 and 14.0.7 return the same files for them. Remove the override once `@strapi/core` depends on glob 14.0.6 or newer.
  * `"@strapi/admin": { "rimraf": "^6.1.4" }`: `@strapi/admin` pins `rimraf` 6.1.3, which depends on `glob` ^13. rimraf 6.1.4 depends on glob ^14. Remove the override once `@strapi/admin` depends on rimraf 6.1.4 or newer.
* `minimatch` 11.0.1 → 11.0.10 inside `@strapi/cloud-cli` ([GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw), high: quadratic compile time for long wildcard patterns; affected 11.0.0 to 11.0.6, fixed in 11.0.7). Scoped override `"@strapi/cloud-cli": { "minimatch": "^11.0.7" }` in `package.json`, for the development Strapi only: `@strapi/cloud-cli` 5.63.0 pins `minimatch` 11.0.1 exactly, and the newest release (5.64.0) still does, so a lockfile refresh cannot reach the fix. `@strapi/cloud-cli` only calls `minimatch(path, pattern, { matchBase: true, dot: true })` to skip ignored files when it packs a project for a Strapi Cloud deploy. 11.0.10 has the same exports and options; it only drops Node 18 from `engines`, which this repo does not support anyway. Remove the override once `@strapi/cloud-cli` depends on minimatch 11.0.7 or newer.
* `minimatch` 9.0.9, 10.2.3 and 10.2.6 → 11.0.10 ([GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4), moderate: `minimatch.escape()` output can match more or less than the literal input; affected 7.4.0 to 11.0.7, fixed only in 11.0.8, with no fixed 9.x or 10.x). Three scoped `overrides` in `package.json`, all for build tooling pulled in by `@strapi/sdk-plugin` (development only), because no parent release reaches the fix:
  * `"nodemon": { "minimatch": "^11.0.8" }`: nodemon 3.1.14, the newest release, depends on `minimatch` ^10.2.1.
  * `"@microsoft/api-extractor": { "minimatch": "^11.0.8" }`: api-extractor pins `minimatch` 10.2.3 exactly, and the newest release (7.60.2) still does. It comes in through `vite-plugin-dts` 4.5.4.
  * `"@vue/language-core": { "minimatch": "^11.0.8" }`: `vite-plugin-dts` 4.5.4 (the newest 4.x, which `@strapi/sdk-plugin` requires) pins `@vue/language-core` 2.2.0, which depends on `minimatch` ^9.0.3.
  All three only call the named `minimatch(path, pattern)` function, which 11.x keeps unchanged; 11.x drops the `AST` and `makeRe` exports, which none of them uses, and none of them calls `escape()`. The same copies were also below the older [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) fix (11.0.1), which this clears too. Remove each override once its parent depends on minimatch 11.0.8 or newer.
* `terser` 5.51.2 → 5.51.4 by lockfile refresh ([GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44), moderate: the `sourcesContent` of an input source map leaks into the output even with `includeSources: false`; fixed in 5.51.3). Build tooling only (vite and the webpack minimizer of the development Strapi); every dependent range (`^5.x`) already allows the fix.
* `ws` 8.21.2 → 8.23.1 ([GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), high: memory exhaustion through unbounded automatic pong responses; fixed in 8.23.0). Development only: `@strapi/data-transfer` (the development Strapi's transfer CLI) pins `ws` 8.21.2 exactly, and the newest release (5.64.0) still does. Scoped override `"@strapi/data-transfer": { "ws": "^8.23.0" }` in `package.json`. `webpack-bundle-analyzer` (`^8.19.0`) shares the same copy. Remove the override once `@strapi/data-transfer` depends on ws 8.23.0 or newer.
* Not fixable here, `react-router` 6.30.6 ([GHSA-7m2v-44vx-v55w](https://github.com/advisories/GHSA-7m2v-44vx-v55w), moderate: open redirect through a tab character in `redirect()` paths; affected 6.4.0 to 7.18.2, fixed only in 7.18.3 and 8.3.1, with no fixed 6.x). Strapi 5's admin requires `react-router-dom` 6, so it stays on 6.30.6 (development dependency and peer only; the Strapi app supplies its own copy). The vulnerable code is not used: exploiting it needs `redirect()` (or `redirectDocument()`) in a route `loader` or `action` with an attacker-controlled destination. This plugin's admin code imports neither, and the Strapi admin creates its data router (`createBrowserRouter`) with `lazy` routes only, with no `loader` or `action` and no `redirect()` call.
* Known, not fixable here: the `npm` CLI bundled in `@semantic-release/npm` (release tooling, CI only) ships its own `glob` 13.0.6. Bundled packages cannot be overridden, and every npm release up to 12.2.3 bundles glob ^13.0.6. `npm audit` keeps reporting this moderate finding until npm bundles glob 14.0.6 or newer.
* Known, not fixable here: the `npm` CLI bundled in `@semantic-release/npm` (release tooling, CI only) also ships its own `minimatch` 10.2.5. Bundled packages cannot be overridden; it stays until npm bundles minimatch 11.0.8 or newer.

## [4.1.1](https://github.com/Schero94/Magicmark/compare/v4.1.0...v4.1.1) (2026-11-25)


### Bug Fixes

* **admin:** clearer click paths, consistent wording and spacing ([#24](https://github.com/Schero94/Magicmark/issues/24)) ([6a4742a](https://github.com/Schero94/Magicmark/commit/6a4742a15d4dea9272923692a90348ae07753d8c))


### Fixed

* Bookmark page: a long bookmark name or description no longer runs over the Content type and Filters columns. The name column wraps like the cards and the popover (the Design System table sets `white-space: nowrap`).
* Bookmarks popover: a long description is cut with an ellipsis instead of making the popover scroll sideways.
* Closing a changed bookmark form asks "Discard changes?" with a "Discard changes" button instead of the generic "Confirmation" / "Confirm".
* The edit dialog offers "Try again" when the bookmark could not be loaded.
* Phones and small tablets: the "Show" and "Content type" selects on the bookmark page are full width, like the search field.

### Changed

* One term per concept: removing the list filters reads "Clear filters" in the filter builder, the filter chip and the bookmark page (was "Clear all" and "Remove all filters"); the visibility "All admins" badge reads "All admin users" like the option, and the option "Specific roles and users" reads "Shared with roles and users" to match the "Shared" badge.
* Filter builder footer: Cancel on the left, "Clear filters" and "Apply" on the right, like the bookmark form and native Strapi dialogs.

# [4.1.0](https://github.com/Schero94/Magicmark/compare/v4.0.5...v4.1.0) (2026-11-20)


### Features

* AND / OR filter builder with groups, live count and filter chip ([#19](https://github.com/Schero94/Magicmark/issues/19)) ([c2ed0a3](https://github.com/Schero94/Magicmark/commit/c2ed0a39dcf7544b1daea11ce0784209980545f9))


### Added

* **Advanced filters build AND / OR filters with one level of groups.** The builder reads as a sentence ("Show entries that match all conditions"), one line per condition. "Add an “any of” group" (with "all") or "Add an “all of” group" (with "any") adds one level of nesting, for example "Category is news and any of (Views is greater than 100, Author is Ben)". Groups are written with Strapi's implicit AND (`filters[$and]` next to `filters[$or]`, or several fields in one `$or` entry), because the Content Manager parses the list URL with a qs depth of 5 and a nested `$or` inside `$and` does not survive it.
* Live count of matching entries while editing (the Content Manager's own list request with `pageSize=1`), an empty state with one-click examples, undo for removed conditions and groups, and focus that follows adding, removing and undoing and returns to the opening button when the dialog closes.
* Field-aware inputs: Yes/No for booleans, the publication status (Draft, Published, Published with or without unpublished changes; the Content Manager's `__status` filter), suggestions from the related entries for relation fields, "Today", "7 days ago" and "30 days ago" for dates. Operators use plain words per type ("is at least", "is on or after", "is empty"); the case-sensitive text variants appear only when a saved filter uses them.
* A summary chip in the list view toolbar shows the whole filter as one sentence when it has parts the native filter tags cannot show ("any" conditions or a group). Selecting it opens the builder; its cross removes every filter. Before, a list filtered with "any" looked unfiltered apart from the entry count.
* The bookmark page shows each bookmark's filters as a sentence instead of "2 filters", and the saved-view summary shows groups.

### Changed

* "Contains", "starts with" and "ends with" on text fields now default to the case-insensitive operators (`$containsi`, ...). Saved filters keep their operator.
* Date-time fields offer before / after operators instead of "is", which matched only one exact instant.

### Compatibility

* No migration. Bookmarks store the URL query as before, and every earlier shape opens unchanged: native `$and` tags, the 4.x "any condition" `$or` list, 3.x root fields (`filters[title][$eq]=…`, `filters[featured]=true`), entries with two operators on one field, and `$and` next to `$or`. The builder reads all of them; the rebuilt filter selects the same entries (`tests/admin-filter-groups.test.cjs`, fixtures in `tests/fixtures/legacy-bookmark-queries.json`). Shapes it cannot show (`$not`, two levels of groups) are flagged in the dialog and stay untouched until you apply.

## [4.0.5](https://github.com/Schero94/Magicmark/compare/v4.0.4...v4.0.5) (2026-11-19)


### Bug Fixes

* **deps:** lift the zod copy of @strapi/utils to 4.6.7 (GHSA-mrhx-c7xc-m3w5) ([#15](https://github.com/Schero94/Magicmark/issues/15)) ([3014725](https://github.com/Schero94/Magicmark/commit/3014725f2c063680b22e5e683f4b166480ba3b86))


### Security

* zod [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) (a large array can exhaust memory during validation; fixed in zod 4.6.6). The plugin's own request validation already runs on zod ^4.6.7, and every array it parses has an upper bound. `@strapi/utils` 5.63.0, a runtime dependency of the plugin, pins zod 4.4.3: the plugin's lockfile now overrides that copy to ^4.6.7, and a regression test fails when any zod 4 below 4.6.6 comes back into the lockfile.
* npm reads `overrides` only in the root project, so a Strapi 5.63 app still installs zod 4.4.3 for its own `@strapi/*` packages until Strapi raises that pin. To patch the app now, add `"overrides": { "zod@4.4.3": "^4.6.7" }` to the app's `package.json`, reinstall and run your tests: zod 4.5 made some string formats stricter.

## [4.0.4](https://github.com/Schero94/Magicmark/compare/v4.0.3...v4.0.4) (2026-11-18)


### Bug Fixes

* **admin:** keep the shared schema cache alive across StrictMode remounts ([#14](https://github.com/Schero94/Magicmark/issues/14)) ([494ba2c](https://github.com/Schero94/Magicmark/commit/494ba2c4a2f3d699c233182f5b539206dd9bc8ba))


### Fixed

* Content type names and filter fields load again after a component that started loading them unmounts. The schema cache (`/content-manager/init` and the list view configuration) is shared by the list view toolbar, the bookmark popover, the homepage widget and the bookmark page, but its requests ran on the abort signal of the first component; when that component unmounted (React StrictMode does this once on every mount), every other component got the aborted request and showed raw content type ids or "Fields could not be loaded". The cache now uses a fetch client that is not bound to one component.
* The bookmark dialog no longer logs the Radix "Missing `Description`" warning: its title is its only label (`aria-describedby={undefined}`), as in the Advanced filters dialog since 4.0.3.

### Tests

* `npm run test:admin`: StrictMode tests for every admin entry point (no duplicate requests, no leaked timers, listeners, connections or observers after unmount, no console errors or warnings), also run against React 19 in an informational CI job.

## [4.0.3](https://github.com/Schero94/Magicmark/compare/v4.0.2...v4.0.3) (2026-11-18)


### Bug Fixes

* keep advanced filters within the list limits of Strapi 5.63 ([#13](https://github.com/Schero94/Magicmark/issues/13)) ([e5d7dcb](https://github.com/Schero94/Magicmark/commit/e5d7dcbca72bca47d42035a3c9839f9dc819a2db))


### Fixed

* Advanced filters stay within what Strapi accepts: at most 100 values for "is one of" / "is none of" and at most 100 conditions with "Any condition" (the `arrayLimit` of Strapi's `strapi::query` middleware; Strapi 5.63 answers a longer list with 400), and at most 20 conditions with "All conditions" (with more, the Content Manager list view does not render on Strapi 5.62 and 5.63). The editor says so next to the fields, in all five admin languages, instead of applying a filter that fails.
* Opening a bookmark whose filters exceed these limits shows a notice that explains how to fix it, instead of a list view that fails. Magic Mark 4.x already refuses to save more than 100 items in one list; older bookmarks can still hold more.
* The Advanced filters dialog no longer logs the Radix "Missing `Description`" warning: its title is its only label (`aria-describedby={undefined}`).

## [4.0.2](https://github.com/Schero94/Magicmark/compare/v4.0.1...v4.0.2) (2026-11-17)


### Bug Fixes

* **readme:** make images and links work on the Strapi marketplace ([#8](https://github.com/Schero94/Magicmark/issues/8)) ([cdace5d](https://github.com/Schero94/Magicmark/commit/cdace5d61dd60dbb56fac392f4cefad7837f5a10))


### Fixed

* README images and links work on npm and the Strapi marketplace: images load from the GitHub Pages copy, LICENSE and CHANGELOG links are absolute, the icon no longer depends on the stripped `align` attribute, and the hero screenshot is no longer repeated in the screenshot table.

## [4.0.1](https://github.com/Schero94/Magicmark/compare/v4.0.0...v4.0.1) (2026-11-16)


### Bug Fixes

* keep saved filters valid for Strapi 5.62 ([#6](https://github.com/Schero94/Magicmark/issues/6)) ([4e97c70](https://github.com/Schero94/Magicmark/commit/4e97c70daac8fd4eb8f99aed41e6dbcb69b57479))

# [4.0.0](https://github.com/Schero94/Magicmark/compare/v3.4.0...v4.0.0) (2026-11-11)


### Bug Fixes

* **admin:** ask before closing a changed bookmark form and keep focus after delete ([c3cf5bb](https://github.com/Schero94/Magicmark/commit/c3cf5bb71a84bbba2b9a33dc0c1f738aa9714a70))
* **admin:** close the row menu with Escape and return focus after row dialogs ([7383059](https://github.com/Schero94/Magicmark/commit/738305963fd2d2ad25ef99cf4f7160b8133ec846))
* **admin:** do not offer internal component id fields in advanced filters ([a7b8547](https://github.com/Schero94/Magicmark/commit/a7b85472b3c3647b462d266f8ff92d788e7f5261))
* **admin:** keep bookmark row actions visible at tablet widths ([46f3a3c](https://github.com/Schero94/Magicmark/commit/46f3a3ca5bc075e4825368eb97d7a8260233eccf))
* **admin:** keep the row menu trigger tooltip from covering menu items ([18708ec](https://github.com/Schero94/Magicmark/commit/18708ec2e1b013a572e5f7d29fa3c98445a5d93c))
* **admin:** show bookmark cards below the large breakpoint ([236b004](https://github.com/Schero94/Magicmark/commit/236b00432c92392132a97b09e4617c626d3f9af5))
* **admin:** show every row menu action without scrolling ([8c4678b](https://github.com/Schero94/Magicmark/commit/8c4678bc292b28b4649ec4e9823373ca81ffc1c6))
* **admin:** use contrast-safe colours for the Shared badge in dark mode ([abfa5df](https://github.com/Schero94/Magicmark/commit/abfa5df266817bd157b02cd73839444fd0982d58))
* align CI installs with lockfile settings ([528f657](https://github.com/Schero94/Magicmark/commit/528f65731a7dabaf1063d6957b4c273f73b04b42))
* build exports before verification in CI ([4bb428e](https://github.com/Schero94/Magicmark/commit/4bb428ed169c34ce1fe8eac56227d84a60d18276))
* close the re-attack findings on manage scope, legacy queries and saving ([48823d1](https://github.com/Schero94/Magicmark/commit/48823d152697164151d5a76d9a11115a890a65c4))
* pass only the id route param and fit the bookmarks popover on small screens ([2dd67d7](https://github.com/Schero94/Magicmark/commit/2dd67d737c5900e942de6382df5fedad2a457e64))
* require bookmark ownership before deletion ([aa5968c](https://github.com/Schero94/Magicmark/commit/aa5968ca43b004e7169fa09eee40eaa5d7f00d54))


### Build System

* ship Magic Mark 4.0 as a free plugin with multi-process fixes and new docs ([#3](https://github.com/Schero94/Magicmark/issues/3)) ([8e93d2a](https://github.com/Schero94/Magicmark/commit/8e93d2a90b58eb81c466700816a64c08c23e347f))


### Features

* **admin:** rebuild the admin UI on the Strapi Design System ([cc3e2da](https://github.com/Schero94/Magicmark/commit/cc3e2dae915c43f61dc4e9855967f7a9202320a7))
* enforce bookmark ownership and improve dashboard ([b2c864f](https://github.com/Schero94/Magicmark/commit/b2c864f55786fa2930350a87d7d485cf697f1e60))
* **server:** make Magic Mark free and secure the bookmark API ([78623b6](https://github.com/Schero94/Magicmark/commit/78623b68d14de96fab08004e22c7698920a0cc55))


### BREAKING CHANGES

* Magic Mark 4 needs @strapi/strapi 5.57 or newer. The
plugin-internal routes /license/*, /roles, /users and /bookmarks/reorder are
removed (sharing lookups moved to /sharing/roles and /sharing/users), every
admin route now checks the new bookmark permissions, and the 3.x permissions
settings.read and settings.update are replaced by six bookmark permissions.
Roles, shares and pins are migrated on the first start; see the CHANGELOG
migration notes.

## 4.0.0 details (written before the release)

Magic Mark 4.0 is free, rebuilt on the Strapi Design System, secured on the server and safe to run
on several Strapi processes at once.

### Breaking changes

- The plugin-internal admin routes `/license/*`, `/roles`, `/users` and `/bookmarks/reorder` were
  removed; the sharing lookups moved to `/sharing/roles` and `/sharing/users`.
- The 3.x permissions **Read** and **Edit** (`settings.read`, `settings.update`) were replaced by
  six bookmark permissions (migrated automatically, see Migration).
- `@strapi/strapi` 5.57 or newer 5.x is required.
- Every admin route now checks the Magic Mark permissions; before, any authenticated admin could
  call every route.

### Migration

1. Update the package, rebuild the admin (`npm run build`) and start Strapi. Roles keep their
   access: `settings.read` becomes Read bookmarks; `settings.update` becomes Read, Create, Edit
   own, Delete own and Share bookmarks.
2. Give **Manage shared bookmarks of others** to roles that should tidy up other users' shared
   bookmarks.
3. 3.x shares (JSON columns) and global pins are migrated on the first start; a pin becomes the
   owner's personal pin. The custom manual order is no longer used.
4. Code that called the removed routes must use `/sharing/roles` and `/sharing/users`. The
   plugin's own admin UI was their only consumer.
5. Several instances: the upgrade adds two tables, and Strapi's schema sync is not safe when
   several processes run it at the same moment (7 of 8 processes stopped with "relation already
   exists" in the test and came up after a restart). Start one instance first, or let the
   platform restart the others.

### Removed

- The license system: license guard, license routes and settings pages, upgrade page, feature
  gates, the 10/50 bookmark limit, the keep-alive heartbeat and every call to the license server.
  No telemetry, no installation ping, no timers, no outbound requests.
- The stored `licenseKey` and `lastValidated` plugin store keys are deleted on the first start.
- `COPYRIGHT_NOTICE.txt`; the plugin is MIT licensed.
- The `@heroicons/react` dependency.

### Added

- Rebuilt admin UI with Design System components only: Bookmarks popover and Advanced filters
  button in the list view toolbar, bookmarks page with search, scope, content type filter, sorting
  and pagination, create and edit dialog with sharing, delete confirmation, dark mode, 320 px
  layouts, five languages.
- Per-user pins (also for shared bookmarks), duplicate, "update with current view", copy link.
- "Pinned bookmarks" homepage widget.
- Six permissions: Read, Create, Edit own, Delete own, Share and Manage shared bookmarks of
  others. Managers see every public or shared bookmark under **Show > All shared bookmarks**, also
  when they are not a recipient and when the owner was deleted; private bookmarks of other users
  stay private.
- Admin user and role deletion clean up shares, pins and private bookmarks.
- CI builds and tests once more against the lowest supported Strapi version (5.57.0).

### Changed

- Package: `@strapi/utils` is a dependency instead of a peer (Strapi apps do not list it, so
  yarn 1 warned about an unmet peer). `@strapi/design-system`, `@strapi/icons` and `react-intl`
  are optional peers because apps get them through `@strapi/admin`; `react` and `react-dom` peers
  are `^18.0.0` like the Strapi 5 app template. Installing into a new Strapi 5.61 app with npm 11,
  yarn 1.22 or pnpm prints no plugin warning (yarn 1 printed four before).
- Package metadata: plain description, `homepage` points at the project site, keywords updated.
- README and project site rewritten: quick start, full permission and API reference, examples,
  security, performance, running several instances, upgrade notes, FAQ; the site has dark mode,
  Open Graph and structured data.
- Bookmark links on the page, in the Bookmarks popover and in the homepage widget, and the "Add
  condition" button, have a 32 px target height without moving their text.
- The Roles field in the bookmark dialog lists the chosen roles as text. Design System 2.2.4 tags
  had remove buttons without an accessible name; roles are removed by unticking them in the list.
- Tab no longer leaves the bookmark dialog and the Advanced filters dialog. Design System 2.2.4
  pauses a Modal's focus trap when it contains a Combobox; both dialogs now loop focus themselves.
- The pagination of the bookmarks page fits phones: below 768 px it shows only the current page
  between the first and the last, and below 520 px it leaves out the page size select. Before, it
  ran past the right edge at 390 px and 320 px.

### Fixed

- Several Strapi processes on one database (tested with 8 processes on Postgres 16):
  - every write to an existing bookmark (edit, share, update view, pin, delete) locks the
    bookmark row first, so parallel share edits no longer leave duplicate share rows, parallel
    pins no longer create two preference rows, a delete no longer deadlocks with a parallel edit,
    and an edit or pin that raced a delete answers 404 instead of leaving orphaned rows;
  - the 3.x permission migration grants each role's actions under a row lock (before, each
    process inserted them and roles ended up with duplicate permissions);
  - the Super Admin role gets the Magic Mark actions under a row lock before Strapi's own unlocked
    Super Admin sync runs, so a simultaneous start no longer duplicates them; leftover duplicates
    are removed at the next start.
- Request validation with strict zod schemas; paths must be Content Manager list views and queries
  are normalised with `qs` (no prototype keys, no `page`).
- Sharing with individual users works (3.x compared numeric ids with documentIds).
- Lists are filtered, searched and paginated in the database; owner names load in one query.
- The user search is paginated and shows email only to admins with `admin::users.read`.
- Applying filters no longer reloads the page; "all conditions" filters use the native `$and`
  shape and show as native filter tags.
- Opening a bookmark replaces the Content Manager's remembered list settings for that content type.
- Bookmark paths work with a custom admin URL; saved views no longer include the page number.
- Advanced filters read fields from the Content Manager, so roles without Content-Type Builder
  access can use them. Internal component keys (`id`, `documentId`) are not offered; a condition
  on a component `documentId` made the list request fail.
- Closing a changed bookmark dialog asks first (Cancel keeps the edits). The row menu closes with
  Escape, row dialogs return focus to the row menu, and deleting a bookmark keeps keyboard focus in
  the page. The Shared badge has enough contrast in dark mode, and below 1080 px the bookmarks
  page shows cards so the row actions never scroll out of view.
- Saved 3.x queries are normalised on the first start like new ones (the page number and unknown
  keys are dropped), and duplicating a bookmark never copies an unnormalised query.
- A search text of up to 1000 characters can be saved. When a view still cannot be saved, the
  dialog says why instead of showing a generic error.
- The Bookmarks popover requests pinned bookmarks separately, so a pin is never cut off, and
  links to the Magic Mark page when a content type has more than 100 bookmarks.
- Unknown paths below the Magic Mark page (old links to pages that no longer exist) show the
  native "Page not found" state with a link back to Magic Mark instead of "Something went wrong".

### Security

- Every admin route requires `admin::isAuthenticatedAdmin` and `admin::hasPermissions`. Before,
  any authenticated admin could call every route, including the admin user list, because the
  admin strategy ignores `auth.scope`.

# [3.4.0](https://github.com/Schero94/Magicmark/compare/v3.3.2...v3.4.0) (2026-02-08)


### Features

* advanced filter redesign with enhanced operators and nested groups ([110e3ae](https://github.com/Schero94/Magicmark/commit/110e3ae7708ac509ee675fff7c10e170ba411b44))

## [3.3.2](https://github.com/Schero94/Magicmark/compare/v3.3.1...v3.3.2) (2026-02-08)


### Bug Fixes

* remaining dark mode issues - light backgrounds and text colors ([1678432](https://github.com/Schero94/Magicmark/commit/167843286aa27ce7054d9a5589db1a4ac5840a23)), closes [#EEF0FF](https://github.com/Schero94/Magicmark/issues/EEF0FF) [#FEE2E2](https://github.com/Schero94/Magicmark/issues/FEE2E2) [#f0f0ff](https://github.com/Schero94/Magicmark/issues/f0f0ff) [#F3F4F6](https://github.com/Schero94/Magicmark/issues/F3F4F6)

## [3.3.1](https://github.com/Schero94/Magicmark/compare/v3.3.0...v3.3.1) (2026-02-08)


### Bug Fixes

* dark/light mode compatibility for entire admin UI ([bcc7711](https://github.com/Schero94/Magicmark/commit/bcc77112396af3fc09dac81f7726c331ade37161))

# [3.3.0](https://github.com/Schero94/Magicmark/compare/v3.2.8...v3.3.0) (2026-01-28)


### Features

* modernize UI with Heroicons and improved modal design ([cc38746](https://github.com/Schero94/Magicmark/commit/cc38746cd5b59b3ab642d9a7db12d06616276249))

## [3.2.8](https://github.com/Schero94/Magicmark/compare/v3.2.7...v3.2.8) (2026-01-04)


### Bug Fixes

* use relative path for menu link ([9e1ba91](https://github.com/Schero94/Magicmark/commit/9e1ba91f3212d90e91e1dd11f26434dde5b22963))

## [3.2.7](https://github.com/Schero94/Magicmark/compare/v3.2.6...v3.2.7) (2025-12-14)


### Bug Fixes

* simplify exports config like magic-sessionmanager ([487215f](https://github.com/Schero94/Magicmark/commit/487215fc0b4bdc6f8bbe3d23ceaf17db78f056fb))

## [3.2.6](https://github.com/Schero94/Magicmark/compare/v3.2.5...v3.2.6) (2025-12-14)


### Bug Fixes

* update package-lock.json for CI compatibility ([92b2d0d](https://github.com/Schero94/Magicmark/commit/92b2d0d2bd4e9eb3458358fb1af1baffe25b92e8))

## [3.2.5](https://github.com/Schero94/Magicmark/compare/v3.2.4...v3.2.5) (2025-12-14)


### Bug Fixes

* clean up README formatting ([fd31589](https://github.com/Schero94/Magicmark/commit/fd3158927ab3f671c70b93ff254e775d163a1d28))

## [3.2.4](https://github.com/Schero94/Magicmark/compare/v3.2.3...v3.2.4) (2025-12-14)


### Bug Fixes

* update optionalDependencies for CI compatibility ([fef0c25](https://github.com/Schero94/Magicmark/commit/fef0c25681577f86e6bd9c8f390e22c3964ab5d2))

## [3.2.3](https://github.com/Schero94/Magicmark/compare/v3.2.2...v3.2.3) (2025-12-14)


### Bug Fixes

* enable npm provenance with OIDC trusted publishing ([9b72e83](https://github.com/Schero94/Magicmark/commit/9b72e8324ebb953f9efd8bf2459d9d8b9b031e2d))

## [3.2.2](https://github.com/Schero94/Magicmark/compare/v3.2.1...v3.2.2) (2025-12-14)


### Bug Fixes

* update release workflow for new npm token requirements ([ae2c41a](https://github.com/Schero94/Magicmark/commit/ae2c41a303f95c06219a9046e55f18a25087aa0f))

## [3.2.1](https://github.com/Schero94/Magicmark/compare/v3.2.0...v3.2.1) (2025-12-14)


### Bug Fixes

* add debug mode documentation to README ([f9ba17a](https://github.com/Schero94/Magicmark/commit/f9ba17a8c0aa5aa3d6357909d8db91bcccc3a5e6))
* add debug mode for plugin logging ([3bc45ba](https://github.com/Schero94/Magicmark/commit/3bc45ba8023dc7676603b46974884c22bb68c6dd))

# [3.2.0](https://github.com/Schero94/Magicmark/compare/v3.1.0...v3.2.0) (2025-12-08)


### Features

* enhance pull request template with query builder specific sections and filter testing checklist ([4c45c89](https://github.com/Schero94/Magicmark/commit/4c45c896e488cdfdb901bcb1d350b90749e36759))

# [3.1.0](https://github.com/Schero94/Magicmark/compare/v3.0.3...v3.1.0) (2025-12-08)


### Features

* enhance GitHub issue templates with query builder specific fields and feature request template ([468275b](https://github.com/Schero94/Magicmark/commit/468275b15fcf6faf3691b3c5fb33020cb706b370))

## [3.0.3](https://github.com/Schero94/Magicmark/compare/v3.0.2...v3.0.3) (2025-12-08)


### Bug Fixes

* update CI workflow to use Node.js 22 for compatibility with dependencies ([bc20bd0](https://github.com/Schero94/Magicmark/commit/bc20bd008d499840fe20f9148a82071edb6d494f))

## [3.0.2](https://github.com/Schero94/Magicmark/compare/v3.0.1...v3.0.2) (2025-12-08)


### Bug Fixes

* add GitHub templates for better open-source collaboration ([2477e70](https://github.com/Schero94/Magicmark/commit/2477e706c924a925a66435121a0a1bee31cad14b))

## [3.0.1](https://github.com/Schero94/Magicmark/compare/v3.0.0...v3.0.1) (2025-12-04)


### Bug Fixes

* **ci:** run build before verify in GitHub Actions ([707403e](https://github.com/Schero94/Magicmark/commit/707403e4de20ce5acc21bb4e4c98305063d2f209))

# [3.0.0](https://github.com/Schero94/Magicmark/compare/v2.0.0...v3.0.0) (2025-12-04)


### Features

* migrate to Strapi v5 Document Service API ([816806c](https://github.com/Schero94/Magicmark/commit/816806c293033643515f29491b6329c0a606f5f8))


### BREAKING CHANGES

* Schema field changes
- Renamed createdBy/updatedBy to creatorId/updaterId (string fields)
- Removed relation dependency on admin::user

Changes:
- Migrated all services from entityService to strapi.documents()
- Migrated controllers from db.query to strapi.documents()
- Removed all emojis from server logs (replaced with [TAG] format)
- Added proper JSDoc documentation to all functions
- Fixed relation handling (now uses string documentIds)
- Added entityService as documented fallback for admin::user
- Updated content-types schema for Strapi v5 compliance

Strapi v5 Rules Compliance:
- strapi.db.query() = 0 (FORBIDDEN)
- strapi.entityService = 1 (fallback only)
- strapi.documents() = 9+ (RECOMMENDED)
- Emojis in code = 0 (NONE)
- JSDoc comments = 41 blocks

# [2.0.0](https://github.com/Schero94/Magicmark/compare/v1.3.1...v2.0.0) (2025-11-01)


### Features

* Migrate repository to Schero94/Magicmark ([e98e473](https://github.com/Schero94/Magicmark/commit/e98e47382c670c98b86b288650321e5c237a5cba))


### BREAKING CHANGES

* Repository location has changed to github.com/Schero94/Magicmark

## [1.3.1](https://github.com/fame361/Magicmark/compare/v1.3.0...v1.3.1) (2025-10-28)


### Bug Fixes

* Correct author name to Schero D. ([aa41c5a](https://github.com/fame361/Magicmark/commit/aa41c5a0e77f2a4d3218a8b15e169683393d0522))

# [1.3.0](https://github.com/fame361/Magicmark/compare/v1.2.0...v1.3.0) (2025-10-28)


### Features

* Complete production release with screenshots ([005cbea](https://github.com/fame361/Magicmark/commit/005cbea5f6080594287d858ae6708852ee921903))

# [1.2.0](https://github.com/fame361/Magicmark/compare/v1.1.0...v1.2.0) (2025-10-28)


### Features

* Production ready with corrected NPM token ([b702a04](https://github.com/fame361/Magicmark/commit/b702a04e96e635ba1dcad31e77dc0e01073c18d1))

# [1.1.0](https://github.com/fame361/Magicmark/compare/v1.0.0...v1.1.0) (2025-10-28)


### Features

* Ready for NPM - Complete Strapi v5 plugin ([75ae6c5](https://github.com/fame361/Magicmark/commit/75ae6c5d1620a704d59ea1531648630e4b0cf6a9))

# 1.0.0 (2025-10-28)


### Bug Fixes

* Add all semantic-release plugins as devDependencies ([0781cf1](https://github.com/fame361/Magicmark/commit/0781cf131619cafd4d81616941b3b685413eb835))
* Add platform-specific SWC binaries for GitHub Actions ([d8c942f](https://github.com/fame361/Magicmark/commit/d8c942fdbd5a21eccc14a65f0de2cc04bafd302e))
* Add rollup platform binaries for CI/CD ([e6944f8](https://github.com/fame361/Magicmark/commit/e6944f8c689f69fb3a04923fbe05a85495abf431))
* Update package-lock.json for semantic-release ([76014b5](https://github.com/fame361/Magicmark/commit/76014b503894a4cfeb5b080d9e2e7fa9870a1e23))
* Update repository URLs to fame361/Magicmark ([2554a24](https://github.com/fame361/Magicmark/commit/2554a24882207c7b1b0d2a2a12563798785ec201))


### Features

* Initial release of MagicMark v1.0.0 ([e8b0b88](https://github.com/fame361/Magicmark/commit/e8b0b888f229d85867f88e36e6390ce7cbdc91e7))
