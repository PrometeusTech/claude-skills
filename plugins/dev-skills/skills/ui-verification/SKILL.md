---
name: ui-verification
description: Rules and review checklist for proving that a user-facing change actually works and looks right — end-to-end and visual testing with evidence, not surface checks. Covers realistic and hostile fixture data (tall, tiny and missing images, long titles, empty and crowded lists, absent optional fields), the viewport matrix (laptop and phone), screenshots that you open and look at, assertions on what the user sees (geometry, order, "the item I clicked is the item that opened"), reproducing a reported bug with a failing test first, mocked versus real-backend runs, and an evidence table in the PR that separates verified from not verified. Use it whenever you add, change, redesign, fix or review a page, a card, a list, a gallery, a modal, a form or a flow in a web frontend, whenever you write or run Playwright / end-to-end tests, and whenever you are about to say that a UI change is "done", "tested" or "verified" — even when the task only says "fix the layout" or "test the rentals area".
---

# UI verification with evidence

A green test run says the rules hold on the data the tests used. It does not say the page looks
right with the photos, names and gaps that production has. The typical failure: every flow test
passes, "no horizontal scroll" passes, and the first real catalog shows cards of five different
heights because one photo was taken with a phone, one is 120 px wide and one is missing. Nobody
lied; nobody looked.

This skill is the standard for "tested" on anything a user sees. Two ideas run through it:
**test with the data production will have, not the data that makes the layout easy**, and **a
claim without evidence is reported as "not verified"**.

## 1. Fixtures shaped like production, then worse

Before writing a test, list what varies in the real data for this screen, and put each variation
in the fixture. A list page rendered from six identical well-formed records proves nothing.

- **Images:** portrait (phone, 3:4 or taller), landscape, square, very small (under the frame
  size), very large, missing, and one that fails to load (404). Use real image files of those
  shapes in the mock, not one placeholder reused.
- **Text:** a title of 3 characters and one of 120; a word with no spaces; diacritics; an empty
  description; a description of ten paragraphs.
- **Collections:** zero items, one, an odd number (so the last row is incomplete), more than a
  page.
- **Optional fields:** each optional field absent in at least one record (no price, no deposit,
  no category, no gallery) — the layout must not collapse or show "undefined", "NaN", "null".
- **States of the domain:** every status the screen can show (available, coming soon, disabled,
  sold out…), not only the happy one. A page built for "bookable" often has a hole where the
  booking panel would be when the item is not bookable.
- **Values that come from the backend rules:** when a figure is derived (a deposit inherited from
  a parent, a price "from"), include the record where the source is the fallback, and assert the
  figure shown — a wrong "none" is a bug the user reads as a lie.

If you cannot know the production data (no access), say which shapes you assumed, and ask for one
anonymized sample or a screenshot. Never copy personal data into fixtures.

## 2. The viewport matrix

Run the visual checks at the widths people use, at minimum:

| Width × height | Why |
|---|---|
| 1366 × 768 | the common small laptop; the first place a layout breaks |
| 1440 × 900 | the common large laptop |
| 390 × 844 | a current phone |

Add a tablet width when the layout has a breakpoint there. The project's own list (in its
`<project>-checks` skill or agent guide) wins when it has one.

## 3. Assert what the user sees

Text assertions ("the title is on the page") are the surface. Add assertions on the things that
were actually reported broken or that can break silently:

- **Geometry:** cards in the same row have the same height (compare `boundingBox()`); media
  frames keep their aspect ratio whatever image is inside; an image is not stretched (rendered
  ratio equals natural ratio when the fit is "contain"); nothing overflows the viewport
  (`document.documentElement.scrollWidth <= clientWidth`) **and** no element overflows its card.
- **Identity:** the thing opened is the thing clicked. Click the Nth thumbnail and assert the
  viewer shows the Nth source, for the first, a middle and the last item — off-by-one errors hide
  in carousels that clone slides, in sorted lists and in paginated lists.
- **Order and count:** the list shows the records in the order the user expects, and the counter
  equals the number of rows.
- **Staying in place:** opening a modal does not navigate; closing it returns focus and scroll
  position; the URL is what a refresh needs.
- **Console:** no errors and no missing-translation warnings during the flow (fail the test on
  `pageerror` and on unexpected `console.error`).

A reported bug gets a test that **fails before the fix** and passes after; run it against the
unfixed code once and keep the failing output for the PR. A fix without that is a guess.

## 4. Look at the screenshots

Taking a screenshot is not looking at it. For every screen × viewport in the change:

1. Capture it with the hostile fixture (full page when the page scrolls).
2. **Open the image and inspect it** — alignment in rows, cropped or stretched pictures, text cut
   mid-word, a large empty area, an element hidden under a sticky bar, contrast, the look of the
   empty and error states.
3. Write one line per capture in the PR: what you saw, or what is wrong.

Snapshot tests (pixel comparison) protect a look that was already approved; they do not approve
it. Add or update snapshots after a human-quality look, never instead of it, and never update a
failing snapshot without opening the diff.

When a design exists (a mock-up, a design file, a description agreed with the owner), compare
each screen against it and list the deviations with a reason. "Matches the design" is a claim that
needs the same evidence.

## 5. Mocked, real backend, real device — say which

| Layer | Proves | Does not prove |
|---|---|---|
| Unit tests of logic (managers, hooks) | the rule | that the screen shows it |
| Mocked end-to-end (`page.route`) | the flow and the look on data **you** wrote | that the API returns that shape |
| Real-backend end-to-end | the contract, auth, roles, real serializers | production data, production CDN and CSP |
| A person on production / a real phone | everything left | — |

Pick the layers the change needs and name them in the report. When the mocked payload is
hand-written, check it against the API contract (or a recorded response) — a test that mocks a
field the backend does not send verifies a fiction. What only a device or production can show
(real photos, a real phone's keyboard and safe area, the CDN) is listed as **left for a person**,
with the exact steps, not reported as verified.

## 6. The evidence table

Every PR that changes what a user sees carries this, filled in honestly:

```markdown
### UI verification
| What | How | Result |
|---|---|---|
| Catalog, mixed image shapes, 1366/1440/390 | e2e/rentals-catalog.spec.js + screenshots opened | equal card heights; no overflow |
| "click photo N opens photo N" | new test; failed before the fix (output below) | passes |
| Bundle detail modal, keyboard | manual in Playwright: Tab / Esc / focus return | focus returns to the trigger |
| Real-backend smoke | `yarn e2e` | 12 passed |
| Production photos, real phone | not verified — needs a person: open /…, check … | — |
```

Rules for the table:

- A row says **how** it was checked and what was observed. "Tested", "works", "looks good" are
  not results.
- Paste the command and the tail of its output for test runs; attach or describe each screenshot.
- **Not verified** rows are mandatory when something in scope was not checked, with the reason
  and what a person should do. A missing row is read as "verified", so leaving it out is a false
  claim.
- If the tests could not run (no browser, no backend, no database), the task is **not done**:
  say so first, not in a footnote.

## Implementation checklist

- [ ] Fixture covers the image, text, collection, optional-field and status variations of §1.
- [ ] A failing test reproduces each reported bug before the fix.
- [ ] Geometry / identity / order assertions for what can break silently, not only text.
- [ ] Screenshots at every viewport of §2, each one opened and described.
- [ ] Compared against the agreed design; deviations listed.
- [ ] Console clean during the flows.
- [ ] Layers named (mocked / real backend); mocked payloads match the contract.
- [ ] Evidence table in the PR, with the "not verified" rows.

## Review / judge checklist

1. Read the fixtures of the new tests: would they have caught a portrait photo, a missing photo,
   a 120-character title, an empty list, an absent optional field? If not, add the record and
   rerun — report what broke.
2. Run the screens yourself at 1366, 1440 and 390 px with the worst record you can build; open the
   screenshots; look for unequal rows, stretched or cropped pictures, cut text, dead space,
   content under sticky bars.
3. For every gallery, carousel, list and pagination: click the first, a middle and the last item
   and check the right one opens.
4. Revert the fix of each "fixed bug" locally: does its test fail? A test that still passes
   protects nothing.
5. Compare the PR's evidence table with what you can reproduce. Any claim you cannot reproduce,
   and any in-scope item with no row, is a finding.
6. Check which layer each claim rests on; a contract or permission claim resting only on a mocked
   test is unverified.
