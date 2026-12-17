# Turnstile in Brief

Written 2026-12-12 by a scheduled run, from `main` at `819946d`. Every claim cites the file, decision (D-number) or pull request it comes from. Where the repository does not say, this brief says **not verified**. This is a sample build on synthetic data. It is not a client engagement and has no users.

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | Two readers. Inside the story: the four invented personas in `prd-turnstile.md`: Priya at the box office, Dev buying four balcony seats, Marisol whose payment was slow, and Theo on the door. Outside it: anyone judging whether the builder can get ticketing arithmetic right where it breaks: the last seat, the expired hold, the late payment. The live demo sits behind a shared password that Shane gives out (D-46, README). |
| **What was decided** | The pool is the truth, so "available" is worked out on every read and never stored (D-2, D-11). Holds are timed to the second, and a payment in progress runs on its own clock (D-12). Money that arrives late is refunded, never seated (D-13). The waitlist head is never skipped (D-15). Refund windows are data, with integer rounding (D-16). Payments are Stripe **test mode** only, and no key ever reaches the repo, a cloud session or CI (D-5). Every member of an org is box-office staff (D-62). The demo resets every night at 06:00 UTC (D-60, D-88). |
| **What was left out** | A seat-map picture (O-9), resale, transfers, promo codes, taxes, live Stripe keys, chargebacks, more than one event per org, a camera scanner, load testing, and sending anything (prd-turnstile.md Non-Goals). There are no real buyer accounts: staff act as a fixture customer (D-32). The PRD-5 hardening items are proposed and not built (`docs/prds/PRD-5-later-hardening.md`). |
| **The complete journey** | The README's seven steps, about ten minutes: sign in on `/demo` and open the event (two pools, four tiers, remaining vs available). Hold two floor tickets and watch the ten-minute countdown. Pay $76.98 with Stripe test card 4242; tickets appear when the signed webhook lands. Try two balcony seats with one gap between them and get `ORPHAN_SEAT`, then hold a side-by-side pair and pay $127.00. Refund one ticket at the box office ($38.49, preview equal to the recorded refund). Read the ledger (captured − refunded = net; CSV in integer cents). At the door, see DO NOT ADMIT before doors, move the event clock, then see ADMIT. A second scan is refused with the first scan's time. |
| **Why someone comes back in week three** | **Not designed for, not verified.** It is a one-event demo. The door step uses up an org until the nightly reset (D-49, D-60, D-88). Nothing in the repository describes or measures a return visit. Inside the story the box office would come back for every on-sale, but only one event per org is built (prd-turnstile.md Non-Goals). |
| **Design** | Six Claude Design artboards (Event, Buy, Buy late payment, Box office, Ledger, Door) and two gap screens were built into the real screens. No new token, web font or dependency was added (D-37). Three reviews (design, UX, accessibility) produced DUX-1 to DUX-13 (prd-turnstile.md). axe-core reports 0 violations on the Turnstile pages, light and dark, desktop and 390 px (`e2e/a11y.spec.ts`; latest recorded run: 40 runs in the PRD-4 gate, NEXT.md 2026-11-24). Seats keep 44 px targets in a sideways-scrolling row on a phone (D-75). **Not looked at on a real phone or with a screen reader** (NEXT.md 2026-11-24, "Not verified"). |

## What it is

Event-venue ticketing for an invented 1,016-seat hall, "The Foundry Hall": an 800-person general-admission floor sold in three price tiers whose allotments add up to 900, and a 216-seat reserved balcony (D-1, D-2, prd-turnstile.md). One event, timed cart holds, Stripe test-mode checkout, a waitlist with timed offers, refund windows, cancellation and door check-in. It is build-log #13, "Event Venue / Ticketing" (prd-turnstile.md).

The problem it takes on: the tier card says "87 Door tickets left", but the floor is full. The PRD puts it this way: "available" is "a formula over three states and a clock". It has to give the same answer at the tier card, the seat picker, the checkout button and the door (prd-turnstile.md, Problem Statement).

## What was built

- **A rules engine** (`src/inventory/`) that decides every command (hold, pay, refund, check in, join waitlist, cancel) and gives each one a code from a closed list. Refusals are recorded too (D-10).
- **A database path** that runs each command in one transaction under a lock, writes an append-only command log, and can rebuild every number from that log (D-21, D-22, D-28).
- **A Stripe boundary** that creates payments, verifies Stripe's signed webhooks and issues refunds, tested in CI against recorded payloads and a published fixture secret (D-5, D-23, D-30).
- **Five screens**: Event, Buy, Box office, Door and Ledger, plus a downloadable CSV (prd-turnstile.md P0-10; `docs/EVAL.md` Phase 3).
- **A hosted demo** on Vercel behind a shared password, with two demo orgs (`acme`, `globex`) and a nightly reset (D-44 to D-47, D-60, D-73).
- **Hardening after a five-lens review** of the live release (57 findings, D-53): the money boundary (PR #9, #10), a demo safe to share (PRD-2, PR #14), payment and refund resilience (PRD-3, PR #15) and first-impression polish (PRD-4, PR #16). All are merged (PR list, 2026-11-23 to 2026-11-30).

## Decisions that shaped it

| Decision | Why it matters to an operator |
|---|---|
| "Available" is derived, never stored (D-11) | A stored number can drift from the truth. A derived one cannot disagree with itself. The fixture ends with DOOR showing 87 remaining and 0 available, because the floor pool is full (`docs/EVAL.md`). |
| "Pool sold out" is a different answer from "tier sold out" (D-10, D-11) | The box office can see which limit stopped the sale. |
| A payment in progress is not killed by the cart timer; late money is refunded (D-12, D-13) | The slow-bank case becomes a named outcome, `PAID_AFTER_TIMEOUT`, not a support ticket. In the fixture, one late payment of 7,698 cents is refunded in full and no seat is issued (`docs/EVAL.md`). |
| The waitlist head is never skipped (D-15) | Nobody behind the head is offered what the head could not use. |
| Refund rules are data, rounded down to the cent, and the remainder stays with the venue (D-16) | $34.99 at 50 % refunds $17.49, and the one cent is visible on purpose. |
| Stripe keys never reach the agent (D-5) | The unattended build sessions and CI never hold a key. The live round trip is a by-hand step for Shane. |
| The nightly demo reset (D-60, D-73, D-88) | A shared demo wears out after one visitor reaches the door step (D-49). The reset puts both orgs back every night at 06:00 UTC, and wipes any test orders with them (D-88). |

## What is measured, and what is not

**Measured, with its limits (D-24).** The TypeScript engine agrees with a separate Python reference model on **2,662 commands (2,510 accepted, 152 refused over 35 refusal codes) and 79 named traps**. It also agrees in 20 shuffled orders, with the same commitment hash `d4d64203…61d43` (`docs/EVAL.md`). The same author wrote the fixture, the spec and the reference model. So this is an upper bound on agreement with the spec. It is not proof that the policy is a good one, that the orphan rule matches any venue's, that the system holds under load, or anything about Stripe beyond its documented signature and idempotency contracts (D-24).

The same 2,662 commands also pass through the database path. Three independent rebuilds agree with each other and with the expected files (`docs/EVAL.md` Phase 2). Concurrency is proven for two writers only: two holds for the last floor ticket produce one `HELD` and one `SOLD_OUT_POOL` (`tests/checkout/cast.test.ts`, D-22).

**Not verified:**
- **A real Stripe test payment has never been made.** O-8, Shane's by-hand round trip, is still empty in `docs/EVAL.md`. Until it is filled, the only allowed claim is: *Stripe boundary tested against recorded payloads and a fixture signing secret.*
- **The live pages have not been clicked through.** The repository last recorded this on 2026-11-21 (`docs/DEMO.md`, "Live demo"): every stop says "not yet clicked through live". Nothing in the repository records a later walk.
- **Which commit production serves now.** Merging to `main` starts a Vercel production build for code changes (CLAUDE.md, `vercel.json` `ignoreCommand`). PRs #14 to #16 merged on 2026-11-30. No later run read Vercel, so the current deployment is not verified.
- **Whether the nightly reset has run on production.** The job is merged (D-88). Its `cron.done` output has not been recorded (NEXT.md 2026-11-26, step 7).
- **Cost after 2026-11-21.** The last measurement is D-52: one billing day, read while still open, team-wide total $0.7402. Neon usage was never read.
- **Visitors, buyers, sales.** None exist and none are claimed. All data is synthetic (D-1).

## Status

- **Live:** https://turnstile.labintelligence.co since 2026-11-21, behind a shared password, with the demo at `/demo` (README; `docs/RELEASE_NOTES.md`). Synthetic data only, Stripe test mode only.
- **Main:** `819946d`. CI on that commit succeeded (Actions run, 2026-12-08).
- **Earlier briefs:** two exec briefs exist as private Claude Docs documents, "Turnstile in Brief" (2026-11-13) and "Turnstile Live in Brief" (2026-11-21), listed in `docs/RELEASE_NOTES.md`. This run could not open them. This file is the in-repo write-up and may repeat some of their points (D-90).

## What is next

1. Shane: run O-8, the live Stripe round trip, and record the ids the same day, because the nightly reset wipes test orders (`docs/EVAL.md`, D-54, D-88).
2. Shane: walk the live demo on a laptop and a phone, and mark each stop in `docs/DEMO.md`.
3. Open product call: refunds still pending at Stripe after 23 hours are not retried automatically (D-70, D-83, D-86).
4. PRD-5, later hardening, when Shane picks it up. It is proposed, not built.
