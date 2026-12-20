Read this when asked to "test", "deep test", "check" or "break" an area, a feature or a release —
work whose output is findings, not code.

# Exploratory test sessions

Scripted tests check what someone already thought of. A deep test session looks for what nobody
thought of, in the running product, and leaves a report another person can trust and repeat.

## 1. Charter before starting

Write it down first, a few lines:

- **Explore** (the area, at which commit / build / environment)
- **with** (personas and roles, data, viewports, tools: browser, API client, database read access)
- **to discover** (the risks: wrong money, leaked data, broken layout, lost input…)
- **Out of scope** and **budget** (how far you will go before reporting).
- **Oracles:** what tells you something is wrong — the product rules document, the API contract,
  the design, the previous behaviour, consistency between two screens showing the same fact.

## 2. Build the map, then vary

List the screens, endpoints, roles and states of the area (read the routes, the policies and the
state machine — do not rely on the menu). Then vary one dimension at a time:

- **Who:** each role, a user of another tenant, a user with two tenants, a just-removed user, an
  anonymous visitor with the URL.
- **Data:** the §3 variations of SKILL.md; the oldest records; records another feature created.
- **Order and interruption:** steps out of order, back button mid-flow, refresh, two tabs, the
  same action twice, session expiring in the middle, slow network.
- **Time:** before / at / after each deadline; midnight; the scheduler having run or not.
- **Limits:** zero, one, the maximum, one past it; the longest text; the largest file.
- **Consistency:** the same fact on every screen that shows it (list, detail, counter, e-mail,
  PDF, the other role's view) and in the API.
- **Platform:** laptop and phone widths, keyboard only, the second language.
- **Failure:** the API or a dependency failing at each step.

Follow surprises: a finding usually has siblings in the next screen that uses the same code.

## 3. Evidence as you go

For every check keep what was done and what was seen: the request and response, the row, the
screenshot (opened and described), the console. A session with no notes is not repeatable and is
reported as impressions, not results.

Do not change production data or send real messages; on shared environments create and remove
your own records. Never print credentials or personal data into the report.

## 4. The report

```markdown
## Deep test: <area> — <commit / build>, <date>
**Charter:** … **Environment:** … **Personas:** …

### Findings
| # | Severity | What happens | Expected (oracle) | Steps to reproduce | Evidence |
|---|---|---|---|---|---|
| 1 | blocker | … | product rule 5.3 | 1. … 2. … | request / response, screenshot |

### Covered (and how)
| Dimension | What was exercised | Result |
|---|---|---|

### Not covered
| What | Why | What a person should do |
|---|---|---|

### Obstacles and suggestions
…
```

- **Severity by user impact:** blocker (cannot ship: wrong money, data leak, broken main flow,
  looks broken on a main screen), major, minor, question (a decision for the owner, not a bug).
- **Looks are findings.** Uneven cards, a stretched photo, dead space, a label that lies ("no
  deposit" when there is one) are reported with the same weight as a wrong status code when the
  user will meet them on a main screen. Never leave them out because "the rules pass".
- **"Not covered" is mandatory** and specific. A report that lists only what passed is read as
  "everything was tested".
- Each confirmed bug becomes a failing automated test when it is fixed (SKILL.md §2).

## Checklist

- [ ] Charter with oracles and scope written first.
- [ ] Map of screens / endpoints / roles / states from the code.
- [ ] Each dimension of §2 varied or listed as not covered.
- [ ] Evidence kept per check; screenshots opened.
- [ ] Report with findings, covered, not covered; visual defects included.
