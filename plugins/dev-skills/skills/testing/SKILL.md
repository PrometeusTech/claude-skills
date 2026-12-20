---
name: testing
description: The standard for testing and for saying something is "tested" — on the backend, the web frontend, end-to-end and on mobile. Covers choosing the right test level, designing tests that can actually fail (red first, break-the-code check, no mirror or mock-only assertions), production-shaped and hostile test data, determinism (time, order, waiting, flakes), mocks that stay faithful to the API contract, the matrices a backend needs (roles × tenants, states, concurrency, time zones, volume), UI and visual verification with screenshots that are opened and described, deep exploratory test sessions with a charter and a findings table, failure triage, and an evidence table that separates verified from not verified. Use it whenever you write, change, run or review tests; fix a bug; test or "deep test" an area; verify a feature, a release or a PR; add or redesign a page, a card, a list, a modal or a flow; or are about to say that something works, is done, tested, verified or passing — even when the task only says "fix the layout", "check the rentals area" or "make CI green".
---

# Testing with evidence

A green run says the rules hold on the data and the paths the tests used. It says nothing about
the paths nobody wrote, the data production really has, or the screen nobody looked at. Most
"tested" work that later breaks was tested honestly but shallowly: identical well-formed fixtures,
assertions on what the mock returned, a screenshot taken and never opened, a claim of "verified"
that rested on a different layer than the bug.

Three rules run through everything below:

1. **A test must be able to fail** for the bug it exists to catch — and you have seen it fail.
2. **Test with the data and conditions production has**, then worse.
3. **A claim without evidence is reported as "not verified".** Silence reads as "verified".

Read the reference for the layer you are working on; read them all for a deep test session:

| Working on | Read |
|---|---|
| Rails / API tests (requests, services, jobs, migrations) | `references/backend.md` |
| Component / hook / manager tests (Jest, Testing Library) | `references/frontend-unit.md` |
| Playwright or any browser end-to-end test | `references/e2e.md` |
| Anything a user sees: pages, cards, lists, galleries, modals, redesigns | `references/ui-visual.md` |
| "Test this area", "deep test", release testing, bug hunt | `references/exploratory.md` |
| A React Native / Expo app | `references/mobile.md` |

The project's own `<project>-checks` skill and agent guide win on commands, accounts, viewports
and conventions.

## 1. Choose the level by the risk

Pick the **smallest test that can fail for this risk**, then add the one layer up that proves the
pieces are wired together. Small tests are fast and deterministic; large tests find wiring and
contract bugs and flake far more often — so few of them, on the flows that matter.

| Risk | Where it is tested |
|---|---|
| A rule, a calculation, a state transition, a parser | unit / service test with literal expected values |
| Who may do what, what the API accepts and returns | request (integration) test, with contract validation |
| A side effect: job enqueued, e-mail, push, file stored | request or service test asserting the effect, plus a job test for what the job does |
| Logic in the UI (formatting, derived state, which button shows) | manager / hook / component test |
| A user flow across screens | mocked end-to-end test (you control the data) |
| Auth, session, roles and serializers really working together | real-backend end-to-end smoke |
| How it looks | visual verification (`references/ui-visual.md`) |
| Real device, real production data, real third parties | a person, with written steps — never claimed |

A bug found at a high level gets its regression test at the **lowest** level that reproduces it,
and stays covered at the level where the user met it when that level is cheap.

## 2. Design tests that can fail

- **Name the break first.** Before writing a test, say which production change must turn it red
  ("removing the tenant check", "rounding before summing"). If you cannot, the test protects
  nothing.
- **Red first, for the right reason.** New behaviour: write the test, run it, read the failure —
  it must fail on the assertion, not on a typo or a missing fixture. Bug fix: the test fails on
  the unfixed code; keep that output. Changing existing behaviour: pin it with a characterization
  test first.
- **Break-the-code check** for the rules that matter (money, permissions, state, dates): change
  the production line (flip the comparison, drop the check, return early), run the tests, see red,
  restore. A test that stays green found nothing. Where a mutation tool exists (Stryker, `mutant`)
  use it on the changed files; surviving mutants name the missing assertions.
- **Expected values are literals worked out by hand**, never computed with the code under test or
  a copy of its formula (a mirror assertion passes with the same bug).
- **Assert outcomes, not internals:** the response, the rows, the enqueued job and its arguments,
  the e-mail and its recipient, what the user sees. Not private methods, not call order that
  nobody depends on, not the wording of a constant.
- **Negatives are half the test.** For every "can", the "cannot": the refused role, the other
  tenant's id, the invalid transition, the malformed parameter, the expired token — with the exact
  status and error code.
- **One reason to fail per test**, named so the failure reads as a sentence about behaviour.
- A test asserting on what a mock returned, a test with no assertion, a test that passes when the
  body of the method is deleted: delete or rewrite it.

## 3. Test data shaped like production, then worse

- List what varies in real data for this feature and put each variation in the data: shortest and
  longest text, diacritics and emoji, zero / one / many / over-a-page collections, every status,
  every optional field absent, the oldest record shape still in the database, values at and just
  past each limit.
- Build the data **in the test** (factories or explicit records) so the reader sees what matters;
  shared fixtures are a hidden world that couples tests. Never assume your record is the only row
  — count by scope, not `Model.count`.
- Figures that are derived (inherited defaults, "from" prices, totals) need the record where the
  source is the fallback.
- No personal data copied from production; build look-alikes. Say what you assumed about
  production shapes when you cannot see them.
- Images, files and uploads use real files of the awkward shapes (see `references/ui-visual.md`).

## 4. Determinism

- **Time:** freeze or travel explicitly and always travel back; test around local midnight, month
  end, and both daylight-saving changes when a rule says "day", "today" or "until".
- **Order:** tests pass in random order and alone. Reproduce an order failure with the seed; fix
  the leak (shared state, a missing reset), never pin the order.
- **Waiting:** wait for a condition with a timeout, never a guessed delay. A real delay that is
  the behaviour (a debounce) is commented as such.
- **Randomness and ids:** seeded or injected; never assert on an auto-increment value.
- **Isolation:** every test builds what it needs and leaves nothing behind (rows, files, jobs,
  feature flags, environment variables, frozen clocks).
- **A flaky test is a bug** — in the test or in the product (a race is a product bug). Find the
  cause. Never get green by re-running, adding a retry, raising a timeout, skipping, or loosening
  the assertion. If the cause cannot be found now, say so in the report with what you observed.

## 5. Mocks and the contract

- Mock only at the boundary you do not own or cannot afford (network, third parties, time). A
  mock of the thing under test proves nothing.
- A mocked response has the **complete real shape**, taken from the API contract or a recorded
  response — not only the fields this test reads, and never a field the backend does not send.
- Hand-written mocks drift. Keep them honest: validate mocked payloads against the OpenAPI
  schema, or have at least one real-backend test over the same endpoint; backend responses are
  validated against the contract in request tests.
- A claim about permissions, the contract or persistence that rests only on a mocked test is
  **not verified** — say which layer each claim stands on.

## 6. Running and triage

- Run the smallest relevant set while iterating, and the project's full local gate once on the
  final commit. "Passing" means you ran it now, on this code, and read the exit code and the
  counts — not that it passed earlier or that another agent said so.
- A red test is one of three things; decide which before touching anything:
  1. **the product is wrong** → fix the product;
  2. **the test is wrong** (it encoded an old decision) → change the expectation and say why, in
     the commit and the report, naming the decision;
  3. **the environment** (service down, port busy, missing browser) → fix or report it; it is not
     a pass.
- Never edit an expectation, a snapshot or a fixture just to match the new output without reading
  the difference and deciding it is intended.
- Failures red on the base branch too are reported as such, with the evidence, not ignored.

## 7. Depth: what "tested" must include

For a feature or an area, "tested" means these were each either exercised or listed as not
verified. Use the topic skills' matrices for the details.

- **Roles and tenants:** every role × every action, including the refused ones and another
  tenant's record (authz-multitenancy).
- **States and transitions:** every status the record can be in, including the illegal moves
  (domain-integrity).
- **Input:** missing, malformed, too long, hostile text, wrong type (text-input-hardening,
  web-security).
- **Twice and together:** double submit, retry, two users at once (idempotency-retries).
- **Time:** before / at / after each deadline, across midnight and time zones.
- **Volume:** zero, one, a page, many pages; query counts do not grow with the list
  (db-performance).
- **Failure of dependencies:** the API returns 500, times out, the upload or the third party
  fails — what does the user see, what is left behind?
- **Side effects:** notifications sent once, to the right people, after commit
  (notifications-integrations).
- **The UI in every state:** loading, empty, error, no permission, long content, each viewport
  (`references/ui-visual.md`, frontend-quality).
- **Old clients and old data:** the previous frontend / mobile build against the new API; records
  created before the change (deploy-safety, mobile-release-compat).

## 8. Anti-patterns

`sleep` / fixed timeouts · asserting on a mock · expected value computed by the code under test ·
identical happy-path fixtures · only positive cases · `.first()` / `nth()` to silence an ambiguous
selector · tests that depend on order or on leftovers · snapshots updated unread · skipped,
retried or loosened tests to get green · "tested manually" with no steps and no observation · a
screenshot attached but not looked at · coverage as the goal · test-only branches in production
code · claiming a layer you did not run.

## 9. The evidence table

Every PR and every test report carries this, filled in honestly:

```markdown
### Test evidence
| What | Level | How (command / steps) | Result |
|---|---|---|---|
| Deposit inherited from product when the rule has none | service + request | `bin/rails test test/services/rentals/deposit_rule_test.rb` | 14 runs, 0 failures; red before the fix (output below) |
| Tenant B cannot read tenant A's booking | request | same file, "foreign tenant" cases | 404 for existing and missing ids |
| Catalog with tall / tiny / missing photos, 1366 / 1440 / 390 | mocked E2E + screenshots opened | `yarn test:e2e e2e/rentals-catalog.spec.js` | equal card heights; no overflow |
| Session + roles end to end | real-backend smoke | `yarn e2e` | 12 passed |
| Break-the-code: removed the tenant scope | — | ran the request tests | 3 failed, as expected; restored |
| Production photos, a real phone | not verified | needs a person: open …, check … | — |
```

Rules:

- A row says **how** it was checked and **what was observed**. "Tested", "works", "looks good"
  are not results.
- Test runs: the command, the counts and the exit status (tail of the output for failures and for
  red-before-fix).
- **"Not verified" rows are mandatory** for anything in scope that was not exercised, with the
  reason and the steps a person should take.
- If tests could not run (no database, no browser, no backend), the task is **not done**; that is
  the first line of the report, not a footnote.
- The table describes the final commit. Evidence from before a later change is stale.

## Implementation checklist

- [ ] Level chosen per risk (§1); the wiring layer above it covered once.
- [ ] Each test seen red for the right reason; each bug fix has a test that failed before it.
- [ ] Break-the-code check on the key rules.
- [ ] Negatives for every positive; exact statuses and error codes.
- [ ] Data with the variations of §3, built in the test.
- [ ] Deterministic: time, order, waits, isolation; no retries / skips / raised timeouts.
- [ ] Mocks carry the real shape and are tied to the contract.
- [ ] §7 list walked: each item exercised or listed as not verified.
- [ ] Full local gate run on the final commit; output read.
- [ ] Evidence table in the PR / report.

## Review / judge checklist

1. For the 3–5 rules that matter most, break the production code and run the tests. Which
   survive?
2. Read the fixtures: would they have caught the awkward record (missing field, long text, other
   tenant, old shape)? Add it and rerun.
3. Look for tests that cannot fail: assertions on mocks, mirror expectations, no negatives,
   over-broad stubs.
4. Run the new tests alone, in random order, and twice in a row.
5. Check each claim in the evidence table against something you can reproduce, and against the
   layer it needs. Unreproducible claims and missing "not verified" rows are findings.
6. Look for green obtained the wrong way in the diff: `skip`, retries, raised timeouts, deleted
   assertions, snapshots replaced wholesale.
7. Walk §7 for the feature and name what nobody tested.
