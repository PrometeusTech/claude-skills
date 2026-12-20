Read this when writing or reviewing component, hook, manager or view-model tests (Jest /
Testing Library; the ideas carry to Vitest and React Native Testing Library).

# Frontend unit and component tests

- **Logic lives in plain classes / hooks and is tested there**, with literal inputs and outputs:
  formatting, derived state, which actions are available, mapping of error codes to messages,
  fallbacks when a field is absent. A table of cases beats one happy example.
- **Component tests use the component as a user does:** find by role, label and text; act with
  user events; assert what is on the screen. No reaching into state, no asserting on class names
  or on how many times a child rendered. If an element cannot be found by role or label, that is
  usually an accessibility defect to fix, not a reason for a test id.
- **Every state is a case:** loading, empty, error, no permission, one item, many, the record
  with each optional field missing, each status. Assert that nothing renders "undefined", "NaN",
  "null" or a raw translation key.
- **Mock the network, not your own modules.** Give the service the full contract-shaped response
  (SKILL.md §5). Mocking the manager the component uses and then asserting it was called tests
  the mock.
- **Async:** await the visible result (`findBy…`, `waitFor` on an assertion); no timers guessed.
  Fake timers only around the code that owns the timer, restored after.
- **Translations:** render with the real i18n resources for at least one case per component so a
  missing key fails; check the second locale has the key.
- **Money, dates, numbers:** assert the formatted string per locale and time zone, with values
  that expose rounding (0.005, 1/3) and midnight.
- **Accessibility at component level** where cheap (`jest-axe`): no violations for the main
  states of a new component.
- **Snapshots of markup are change detectors**, not tests — prefer explicit assertions; keep a
  snapshot only for small, stable output and read every update.

## Checklist

- [ ] Rules tested in the manager / hook with a case table.
- [ ] Components queried by role / label; each state covered; no "undefined" / raw keys.
- [ ] Network mocked with contract-shaped data; own modules not mocked.
- [ ] Locale formatting and translations exercised.
