# Changelog

What changed in CreativeFX web, newest first.

## 0.1.1 — 2026-12-13

### Security

- **CodeIgniter v4.7.3 → 4.7.7** (`.`): `composer update codeigniter4/framework --with-dependencies`; only the framework entry in the lock file moves. Fixes GHSA-fwrw-3m6c-cwjh (SQL injection through positional binds after backslash-escaped literals), GHSA-844g-vp44-q5q7 (deleteBatch SQL injection), GHSA-r6ww-xrh2-fhv4 (double-decoded URI paths), GHSA-c588-m3r4-fr4j (wildcard getValidated), GHSA-xvgh-pg9q-6xg7 and GHSA-9mvf-vfhw-368r (validation DoS).
- `app/Config` brought to the 4.7.7 app starter: `WorkerMode` no longer persists `routes`; `View::$restrictParserConditionals` (off, matching the default); `Events` reads `zlib.output_compression` as a boolean; `App` PATH_INFO comment.
- `tests/unit/FrameworkVersionTest.php`: fails the suite if the lock drops below 4.7.7 or `routes` returns to the worker-mode list.
- Audit of the advisories' patterns in this code: nothing reachable (details in the PR).
