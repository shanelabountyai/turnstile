# Turnstile: technical write-up

Written 2026-12-12 by a scheduled run, from `main` at `819946d`. It is the technical companion to `docs/BRIEF.md`. Every claim cites a file, decision (D-number), pull request or test. Where the repository does not say, it says **not verified**. Synthetic data only, Stripe test mode only, and no claim about any venue's policy, ticketing law or fire code (README banner).

## 1. Architecture

```
fixtures/ (seed 20261109) ──► src/inventory/  pure engine: (state, command) → (state, result)
                                   ▲
                                   │ Engine.hydrate(rows)            (D-28)
src/app/o/[org]/events/… ──► src/checkout/cast.ts  one transaction per command:
   Buy · Box · Door ·             pool advisory locks → hydrate → advance(at) + command
   Event · Ledger                 → delta rows + one CommandLog row  (D-22, D-28)
        │                                  │
        └── src/checkout/read.ts ◄─────────┘  readEvent: hydrate + advance in memory, no write,
                                               shared locks, no torn read  (D-31)
src/checkout/stripe.ts  StripeLive | StripeRecorded (fixtures/stripe/)   (D-30)
src/checkout/webhook.ts signature (t, v1, HMAC-SHA256, 300 s) → cast    (D-5, D-23)
src/checkout/notices.ts outbox rows made undrainable, nothing sent       (D-33)
src/checkout/demo-reset.ts nightly, DEMO_MODE only                        (D-60, D-73)
```

- **Stack.** A clone of saas-foundation (cloned at v1.6.1; `FOUNDATION_VERSION` reads v1.7.0 after PRs #3 to #5): Next.js 16, Prisma 7, PostgreSQL 17, vitest, Playwright (CLAUDE.md, D-4, D-50). Billing was removed. Orgs, roles, invites, audit and the outbox were kept. Share links, SSO and API keys are unwired, and RLS is off (D-6). Port 7700 (D-4).
- **The engine** is one class in `src/inventory/engine.ts`. The state is one object whose rules reference each other at every step, so it was not split per concern (D-27, "Layout"). It imports no database, clock, randomness, network, Stripe or model client. `npm run inventory:lint` enforces that and also greps the six screen files for arithmetic (D-8, D-31; `docs/EVAL.md` Phase 3).
- **Lineage.** `canonical.ts`, `errors.ts` and the timestamp brand were ported from Quorum. `cents.ts` was written fresh, because LoanBook's money module was not readable from the cloud. The design system and contrast tool also came from Quorum (D-27, D-35 lineage row, `docs/portfolio-overlap.md`). The event-queue fixture generator is new here (D-19, `docs/portfolio-overlap.md`).

## 2. The hard problems and how they were solved

| Problem | Rule | Where it is proven |
|---|---|---|
| Tiers over-allot a shared pool (900 over 800) | `available = min(allotment − sold − held, pool_capacity − pool_sold − pool_held)`, derived on every read. `SOLD_OUT_POOL` is checked before `SOLD_OUT_TIER`. A refunded ticket returns to its tier and pool even when the tier is off sale (D-11). | GT-03; end state DOOR 87 remaining / 0 available (`docs/EVAL.md`) |
| A hold that dies at a given second | `advance(at)` expires holds with `expires_at <= at` **before** the command at `at` runs. The expiry second is inclusive (D-8, D-12). | GT-04; 77 expired holds in the fixture |
| The payment that lands after the hold died | `PAY_START` moves `HELD → PAYING` on its own timeout, and the cart TTL stops applying. A success after the timeout is `PAID_AFTER_TIMEOUT`: full refund, no tickets. A repeated webhook is `PAYMENT_DUPLICATE` (D-12, D-13). | GT-08, GT-12; one 7,698 ¢ late-money refund in the fixture |
| A single seat stranded between two taken seats | An orphan is an `OPEN` seat with both neighbours taken. A hold that raises a row's orphan count is `ORPHAN_SEAT`. Row-end singles are allowed (D-14; O-1 names the variant). | GT-05; the Buy screen names the seat it would strand and keeps the pick ticked (D-77, D-80) |
| A fair waitlist | FIFO by `(joined_at, entry_id)`, `HEAD_BLOCKS`. An offer is a timed hold, and an ignored offer is dropped and the next head offered in the same tick. `SKIP_TO_FIT` is `RULES_INVALID` (D-15). | GT-09, GT-10; 75 entries, 5 offers in the fixture |
| Refund windows and rounding | Policy rows in whole days on one axis. `price × bps // 10000`, the remainder stays with the venue, and a fee flag per window (D-16). Integer cents everywhere; the bps division is BigInt (D-27). | GT-06, GT-07 (3,499 → 1,749) |
| Time without time zones | `YYYY-MM-DDTHH:MM:SS` strings compared lexically. Arithmetic is integer seconds on the same axis, with half-open windows. No `new Date(string)` (D-9). CI runs under `TZ=America/Chicago` (`.github/workflows/ci.yml`). | `inventory:lint`; GT-01, GT-02, GT-06 |
| Order independence | Commands are evaluated in `(at, cmd_id)` order whatever order they arrive in (D-8). | 20 seeded shuffles give the same tables and commitment (`tests/inventory/shuffle.test.ts`) |
| Two writers, one last seat | One transaction per command. It takes `pg_advisory_xact_lock` on every pool of the event in sorted order, because the waitlist fill can move inventory in any pool (D-22 as built). | `tests/checkout/cast.test.ts`: one `HELD`, one `SOLD_OUT_POOL`. Two writers only. |
| Stored rows that could drift from the rules | Hydrate-and-delta: the command log is the truth, and the stored rows are a projection of it. `inventory:eval:db` replays the log through the pure engine and compares (D-28). Append-only and transition-guard triggers (D-21). | `docs/EVAL.md` Phase 2: readEvent = recount = replay = expected files |
| Stripe without a key where the agent runs | One interface with two implementations, `StripeLive` and `StripeRecorded`. The signature check is a pure function with `nowSeconds` as a parameter. Idempotency keys are `<event UUID>:<id>`, because both demo orgs share one Stripe test account (D-30, D-56). | `tests/checkout/webhook.test.ts` (11 tests) |
| Notices that must never send | Outbox rows are queued with `attempts = MAX_ATTEMPTS`, so the template's drain never selects them. The template-owned worker was not edited (D-33). | 451 order confirmations + 5 offer notices, 0 sent or drainable (`docs/EVAL.md`) |

## 3. Testing and gates

- **Reference model.** `tools/build_fixtures.py --seed 20261109` and `tools/reference_alloc.py --write-expected` produced the frozen fixtures. `npm run fixtures:check` re-verifies their hashes against `fixtures/MANIFEST.json` (CLAUDE.md, D-25). An expected value is never edited to pass a test (D-25).
- **`npm run inventory:eval`.** 2,662 commands (2,510 accepted, 152 refused over 35 codes) match the seven `expected_*` files and `expected_summary.json`. Commitment `d4d64203ae84f69cbc2b4e42e4297ac7dc01c151465dd147b7ce4638fef61d43` (`docs/EVAL.md`). It matched on the first run, with no oracle change (D-27).
- **Negative proofs.** Changing one quantity in a copy of the fixtures makes the eval exit 1 at row 67. Adding `Math.random` to the engine makes the lint fail (`docs/EVAL.md`).
- **Latest recorded local gate** (PRD-4 branch, 2026-11-24, cloud sandbox): vitest 589 passed, 33 skipped, 4 failed; Playwright 58 of 59 passed (NEXT.md 2026-11-24). The 4 vitest failures are the template's `inv-34-export` tests. They fail only when migrations go in by `psql` and pass in CI (D-79 (6)).
- **CI** (`.github/workflows/ci.yml`) runs on pull requests and on pushes to `main` against Postgres 17. The `ci` job runs the matrix leg `rls: off` (shown as `ci (off)`), and a second job is `modules-removed`. The last run on `main`, at `819946d`, succeeded (Actions, 2026-12-08).
- **Production build guard.** A Vercel Production build is refused, with variable names listed, when one of 11 variables is missing or wrong. That includes a live Stripe key, the published fixture secret, and a demo password shorter than 16 characters (D-45, D-66).

## 4. What broke, and what was learned

- **The demo password gate was never called.** The deploy-prep run found that nothing invoked the template's gate, so a public `DEMO_MODE=1` URL would have signed anyone in as an owner. `src/proxy.ts` now calls it, and the site fails closed with a 503 when the password is unset (D-46).
- **Refund ids collided across orgs.** The engine numbers refunds per event, and both demo orgs share one Stripe test account. So `R-00001` in `acme` and in `globex` would have reused one idempotency key. Keys are now prefixed with the event UUID (D-56, review CODE-1).
- **A success after a failed payment kept the money.** D-56's cancel narrowed the window but did not close it. The boundary now refunds that success in full (D-58). The matching engine rule is deferred (D-64).
- **Two security findings were wrong.** The review's SEC-1 and SEC-2 said a demo owner could reach destructive settings. Building the lockdown broke a template test, and reading why showed the template already refuses demo sessions there. The change was reverted (D-55).
- **Tests that would have expired on a date.** Two checkout test files cast holds against the wall date, so 4 of their 19 tests would have gone red from 2026-12-01. The independent pre-merge review caught it, and the event clock is now pinned in tests (D-87).
- **The database eval found two trigger gaps.** One command can free and re-hold a seat in the same tick. The refund row also needs one late write of Stripe's refund id. Both are now admitted explicitly (D-21 as built).
- **An intermittent end-to-end test.** `e2e/event-clock.spec.ts` once matched two alerts with one locator. The fix scopes each press to its own alert (D-84 (4); commits `2a72f88`, `04240e8`).
- **Briefs with wrong numbers.** Several run briefs named a decision number the file did not have. Each run continued the file's own sequence and recorded the gap (D-50, D-51, D-57).
- **The sandbox.** Cloud sessions cannot download the Prisma schema engine (403) or reach Stripe. Migrations go in by `psql`, and CI decides (D-7, NEXT.md 2026-11-20).

## 5. Limits and not verified

- **D-24 applies to every number above.** The same author wrote the fixture, the spec and the reference model.
- **Live Stripe has never been exercised.** O-8 is empty (`docs/EVAL.md`). "Payment received by Stripe" (D-71) is built from Stripe's documented statuses and has not been observed. Its commit can be reverted on its own if O-8 shows otherwise (NEXT.md 2026-11-24).
- **Refund retry gap.** The nightly job retries a pending refund at most once, and only while it is under 23 hours old. A refund created between 06:00 and 07:00 UTC gets no automatic retry. This is an open product call (D-70, D-83, D-86).
- **No load test, no latency figure.** About 17 statements per read and 20 or more per command were counted, not timed (`docs/prds/PRD-5-later-hardening.md` item 23).
- **Known open items, proposed and not built** (PRD-5): the seed's load and clock-offset are two transactions; the event clock jumps at DST; the CSP is `frame-ancestors 'none'` only; demo casts have no rate limit; the seat grid has 72 Tab stops through an empty section.
- **Not verified in this run:** the live site, the Vercel deployment now serving, the nightly reset's output on production, Neon usage, and anything on a real phone or with a screen reader.

## 6. Sources

`CLAUDE.md` · `README.md` · `prd-turnstile.md` · `docs/decisions.md` (D-1 to D-89, O-1 to O-9) · `docs/EVAL.md` · `docs/DEMO.md` · `docs/DEPLOY.md` · `docs/RELEASE_NOTES.md` · `docs/domain-brief.md` · `docs/portfolio-overlap.md` · `docs/prds/` (PRD-1 to PRD-5) · `docs/audits/FIVE-LENS-2026-11-21.md` · `NEXT.md` · PRs #1 to #18 (all merged) · `.github/workflows/ci.yml` · `vercel.json`.
