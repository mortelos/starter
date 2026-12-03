# Changelog

## Unreleased

- `AGENTS.md` "Before you report done": while building, run only your own test files and `composer test:arch`; run the full suites once at the end. The measured core of the Livewire agent loop said "run only your own test files while building"; the compact starter file had dropped it.

- Switch `AGENTS.md` to the compact agent rules (`mortelos/agent-standards` 0.1.58 short index, `mortelos/dev-tools` 0.7.7 `--compact`): 87 KB to 13 KB, with a short starter part and a "Before you report done" list. The full rule text stays in `vendor/mortelos/agent-standards/resources/mortelos/agent-rules/AGENTS.md`.

- Add a page-weight test (every page and one list row, `tests/Feature/PageWeightTest.php`) with a small scale seeder, the `heavy-in-loop` audit check and `mortelos/ui` 0.6.84 with `mortelos/dev-tools` 0.7.6.

## 0.19.0 (2026-11-25)

- Recheck governance access on every roles-page request and enforce password confirmation, password defaults, and unique lowercase email validation in account Actions.
