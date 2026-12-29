# AGENTS.md — judy-polyfill

Pure-PHP polyfill for `ext-judy` (`orieg/php-judy`).

## Verification
- Run `php tests/behavior.php` and `php tests/parity.php` (when `ext-judy` is loaded) before opening a PR.
- CI enforces `orieg/discipline` diff gates (`discipline.toml`); do not weaken tests, drop assertions, or loosen CI checks to get a green build.
