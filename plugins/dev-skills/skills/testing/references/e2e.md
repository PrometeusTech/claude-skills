Read this when writing, running or reviewing browser end-to-end tests (Playwright).

# End-to-end tests

## Two kinds, two purposes

| | Mocked (`page.route`) | Real backend |
|---|---|---|
| Proves | the flow, the states and the look on data you control | login, session, roles, serializers, the contract in practice |
| Data | hostile fixtures (SKILL.md §3), every state, every error | seeded personas; created through the API in the test |
| Count | one flow per role and feature, plus the error paths | a small smoke over the critical journeys |
| Blind spot | whether the API really answers like that | rare states that are hard to seed |

A mocked spec's payloads come from the contract or a recorded response. When a flow matters
(money, permissions, sign-in), it has both.

## Writing them

- **Locators by what the user perceives:** role and accessible name → label → text → test id →
  CSS last. A locator must match exactly one element; `.first()` / `.nth()` to quiet a strictness
  error hides a duplicate — fix the locator or the page.
- **Web-first assertions** (`await expect(locator).toBeVisible()` / `toHaveText` / `toHaveURL`)
  retry by themselves. Never `waitForTimeout`; avoid `networkidle`; do not assert on a value read
  once (`expect(await locator.isVisible())`). For non-DOM state use `expect.poll`.
- **Wait for what the user would see** before acting: the row, the heading, the enabled button —
  not for a request to finish.
- **Isolation:** each test starts from a clean context and creates its own data (through the API
  for the real backend); no test depends on another's leftovers or order. Log in once per role
  with stored state instead of through the form in every test, except in the login tests.
- **Assert the request too** when the flow sends one: the method, the path and the body the user
  filled in — a form that shows "saved" but sent the wrong payload is the classic mocked-test hole.
- **Identity and geometry assertions** for lists, galleries and layouts
  (`references/ui-visual.md` §3).
- **Fail on console errors and page errors** during the flow; allow-list known noise explicitly.
- **Error paths:** abort or fail the route (500, 403, 422 with a code, timeout) and assert what
  the user sees and that the form keeps their input; double-click submit sends one request.
- **Navigation:** open the URL directly, refresh mid-flow, go back and forward.
- **Third parties** (payments, maps, analytics) are stubbed; nothing in a test leaves the machine.

## Running them

- Run the specs of the area you touched while iterating; the suites the project requires before
  the push. Traces off by default, on for the rerun of a failure.
- A failing test: open the trace / screenshot / video before changing anything; decide product,
  test or environment (SKILL.md §6).
- A test that fails once in a while is reproduced with `--repeat-each` and fixed at the cause — a
  missing wait for something visible, shared data, a real race in the app.

## Checklist

- [ ] Mocked flow per role with error paths; real-backend smoke for critical journeys.
- [ ] Role / label locators, strict; web-first assertions; no fixed waits.
- [ ] Own data, clean context; request payloads asserted.
- [ ] Console clean; deep link, refresh, back covered.
- [ ] Failures diagnosed from the trace; no retries or raised timeouts to get green.
