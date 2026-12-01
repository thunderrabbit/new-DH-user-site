# JavaScript on this site

The site loads **no third-party JavaScript library**: no CDN script, no npm
package, no import map, no `import` statement, no build step. Everything it
runs is its own code, listed below.

Looked at 2026-12-01 with `grep -rn "<script\|\.js['\"]\|importmap\|import .* from"`
over `templates/`, `wwwroot/`, `classes/` and `prepend.php`. `package.json`
does not exist; `composer.lock` holds dev tools only and ships no script.

## Libraries from somewhere else

None. Nothing has a version, a CDN path or a dependency to track.

## The site's own scripts

### wwwroot/js/send-as-hex.js

Sends each password field as the hex of its UTF-8 bytes under `<name>_hex`, so
DreamHost's firewall never reads the password (decoded by
`classes/Input/PasswordField.php`). Plain ES5-style script, no dependencies.
Served at `/js/<SEMVER>/send-as-hex.js`; `wwwroot/js/.htaccess` strips the
version segment (see "Cache-busting assets" in CLAUDE.md).

Loaded at, written exactly as the code has it, via `\Version\Site::SEMVER`:

- `templates/login/index.tpl.php:11`: `src="/js/<?= \Version\Site::SEMVER ?>/send-as-hex.js"`
- `templates/login/register.tpl.php:11`: `src="/js/<?= \Version\Site::SEMVER ?>/send-as-hex.js"`
- `templates/profile/index.tpl.php:59`: `src="/js/<?= \Version\Site::SEMVER ?>/send-as-hex.js"`

### templates/admin/migrate_tables.tpl.php (inline, lines 2-26)

An inline `<script>` block: `applyMigration()` posts a migration file to
`/admin/apply_migration.php` with `fetch()`, sending the CSRF token in the
`X-CSRF-Token` header. No dependencies.

## For later steps

- No library means no version steps to order; the track has nothing to upgrade.
- The inline script in `migrate_tables.tpl.php` is why Headers.php sends no
  `script-src`; moving it to a file under `wwwroot/js/` would let a later step
  add one.
- Any script PHP names (`addScript(...)`, a `.js` string): none today.
