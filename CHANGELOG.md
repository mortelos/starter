# Changelog

## Unreleased

## 0.20.0 (2026-12-30)

- `livewire/livewire` 4.4.8 → 4.4.14 (critical: GHSA-cj62-77f8-5j8p, remote code execution through components that use `WithPagination`). Apps made from an earlier starter need `composer update livewire/livewire` too.

- `tests/Feature/UiGuardTest.php` fails on a `cls:` above 0.01 in a browser test unless the line says why (`UiGuard::assertNoRaisedShift()`, `mortelos/ui` 0.6.99); it runs in `composer test:arch`. `AGENTS.md` (`mortelos/agent-standards` 0.1.59) says at `row-action` how a row leaves a list without layout shift: at the click, with the rows below sliding up by `transform`. In the Livewire agent loop builders raised the limit in 28 of 180 runs, nearly all for a row that leaves a list. With it `livewire/livewire` 4.4.6 → 4.4.8 (same trusted hash as UteqOS): the kit's `$wire.$interceptMessage()` cleanup threw `messageInterceptorCallbacksByComponent.delete is not a function` on 4.4.6.

- `AGENTS.md` "Before you report done": run only your own test files and `composer test:arch`, also at the end; the full suites run in CI on the pull request. Check s1 of the Livewire agent loop (04-12-2026, 36 runs) measured the end run of the full suites: the starter text took 2.0 times as long as the measured core (Claude spent 2 to 5 minutes per task in `composer test` and `composer test:browser`), with the same greens.

- `AGENTS.md` "Before you report done": while building, run only your own test files and `composer test:arch`; run the full suites once at the end. The measured core of the Livewire agent loop said "run only your own test files while building"; the compact starter file had dropped it.

- Switch `AGENTS.md` to the compact agent rules (`mortelos/agent-standards` 0.1.58 short index, `mortelos/dev-tools` 0.7.7 `--compact`): 87 KB to 13 KB, with a short starter part and a "Before you report done" list. The full rule text stays in `vendor/mortelos/agent-standards/resources/mortelos/agent-rules/AGENTS.md`.

- Add a page-weight test (every page and one list row, `tests/Feature/PageWeightTest.php`) with a small scale seeder, the `heavy-in-loop` audit check and `mortelos/ui` 0.6.84 with `mortelos/dev-tools` 0.7.6.

- Governance approvers who sign in with a password must confirm two-factor authentication before they can use the app, and cannot turn it off (`EnsureApproverHasTwoFactor`, `starter.auth.require_two_factor_for_approvers`, default `true`). Password login also has a limit of 5 attempts per minute per account and fires `Illuminate\Auth\Events\Failed` (#84).

- `SharePolicyCacheForRequest` puts the policy cache in the container for one request instead of binding it, so a queue worker no longer keeps answering with rights that were revoked (#83).

## 0.19.0 (2026-11-25)

- Recheck governance access on every roles-page request and enforce password confirmation, password defaults, and unique lowercase email validation in account Actions.
