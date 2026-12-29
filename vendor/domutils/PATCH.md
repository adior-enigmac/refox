# Patched domutils 3.2.2 (temporary)

Upstream domutils 3.2.2 is affected by three DoS advisories fixed only in 4.1.0:
- [GHSA-42h4-gpjh-8xhf / CVE-2026-145165](https://github.com/advisories/GHSA-42h4-gpjh-8xhf) — quadratic `removeSubsets()` (#120)
- domutils #118 — quadratic `find()` / `findAll()` via `unshift()`/`shift()` stacks
- domutils #121 — quadratic `compareDocumentPosition()` via `unshift()` ancestor chains

There is no fix for domutils 3.x; 4.1.0 fixes these but breaks `cheerio@1.2.0`,
which `web-ext` → `addons-linter` depends on (`adapter.isTag is not a function`).

This copy is `domutils@3.2.2` with the 4.1.x fixes backported into both CJS
(`lib/`) and ESM (`lib/esm/`) builds:
- `helpers.js`: `removeSubsets()` set/map algorithm, `compareDocumentPosition()`
  linear ancestor-chain construction
- `querying.js`: `find()` and `findAll()` using stack `push()`/`pop()`

All other files are unchanged. It is wired as a direct `devDependency`
(`"domutils": "file:vendor/domutils"`) so Yarn hoists it for all transitive
`domutils@^3.0.1` / `^3.2.2` requests. When editing files here, run
`yarn install --check-files` to refresh the copy in `node_modules`.

**Remove this directory and the `devDependency` once `cheerio` publishes a
release depending on `domutils >= 4.1.0` and `web-ext`/`addons-linter` adopts it.**
Tracked by the daily `domutils upstream fix watcher` automation; upstream
release requests: https://github.com/cheeriojs/cheerio/issues/5650.
