---
name: implement-pr
description: Workflow for implementing a feature, fix or refactor as one reviewable pull request in a real codebase — read the project rules and the plan, load the matching topic skills, write tests first, keep scope tight, verify locally with the project's own CI steps, self-review, and report honestly. Use it whenever the user asks to implement, build, add, fix or refactor something that will end up as a PR ("implement step 3 of the plan", "add the documents page", "fix the upload bug", "do the next item in the plan"), especially in multi-repo (backend + frontend) projects.
---

# Implement a change as one clean PR

The goal is a PR a reviewer can merge with confidence: it does what the plan says, nothing more,
it is proven by tests and by the project's own checks, and it says honestly what it did not do.

## 1. Load context before touching code

1. Read the project's agent instructions (`AGENTS.md`, `CLAUDE.md`, contributing docs) in every
   repo you will change. They override generic habits here (naming, layering, language of
   user-facing messages, how to run things).
2. Read the plan / issue / section you are implementing, plus any "discovered", "follow-up" or
   "decisions" notes that target it. Decisions already taken are not reopened in the PR.
3. Decide which topic skills apply and follow them while building, not only at review time:
   - files, attachments, downloads, storage/CDN, upload validators → **file-uploads-cdn**
   - any endpoint, action, policy, role, serializer field, route guard → **authz-multitenancy**
   - lists, filters, search, serializers over associations, migrations, indexes, big pages →
     **db-performance**
   - any free-text field (titles, tags, names, file names), uniqueness or de-duplication →
     **text-input-hardening**
   - create endpoints, idempotency keys, retries, concurrent writes, external HTTP clients →
     **idempotency-retries**
   - params, redirects, fetching URLs, cookies/CORS, logging, analytics events, error handling,
     public endpoints → **web-security**
   - pages, forms, modals, routes, translations, data fetching → **frontend-quality**
   - **always: testing** — how to choose the level, design tests that can fail, and report
     evidence; with its reference for the layer you touch (backend, frontend unit, end-to-end,
     UI / visual, mobile)
   - migrations, env vars, jobs, dependencies, breaking API changes, deploy order →
     **deploy-safety**
   - statuses, amounts, dates and ranges, bookings/stock, counters, soft delete, audit trail →
     **domain-integrity**
   - e-mails, notifications, message templates, webhooks, provider clients →
     **notifications-integrations**
   - a mobile app (React Native / Expo), or a backend endpoint a mobile app calls → the
     **mobile-skills** plugin: **mobile-release-compat** (any API change a shipped build sees,
     app config, native dependencies, store-facing changes), **mobile-offline-lifecycle** (data
     fetching, mutations, caches, local storage), **mobile-security** (session, storage, links,
     WebViews, keys), **mobile-push-deeplinks** (push, links into the app), **mobile-ui-quality**
     (screens, forms, lists); for files also `file-uploads-cdn/references/react-native.md`
   Most features touch at least two. Also read the project's own `*-checks` skills in
   `.claude/skills/` of each repo, if any: they hold the project's rules and win over the generic
   ones. If something important is unclear (a product rule, who may
   do what), ask before building rather than guessing in code.

## 2. Tests first

Write the tests that express the requirement and watch them fail for the right reason, then
implement. For behavior changes to existing flows, first pin current behavior (a characterization
test), then change it on purpose and show the diff of expectations. Cover the matrices the topic
skills name (roles × tenants, accepted × rejected file types, 2 vs N query counts, hostile strings,
same-key concurrent requests). Assert effects, not fields: rows and storage objects left after a
failure, the file name actually served, the second request's outcome.

## 3. Keep the scope tight

- Implement what the plan says. Bugs or improvements you notice outside it go into the plan's
  "discovered" list (or the PR description) with a proposed follow-up — not silently into this PR.
- Changing shared infrastructure (upload pipeline, auth, base controllers, global interceptors) is
  in scope only if the feature needs it, and then every other consumer gets a regression check.
- Follow the project's layering (thin controllers, services, policies, serializers; managers /
  view-models on the frontend). Match surrounding code style.
- API changes update the contract (OpenAPI source files, generated bundle, error codes and their
  translations) in the same PR; the frontend syncs the contract instead of hand-writing types.

## 4. Verify like CI would

- Find the project's CI definition and any local runner script (`bin/ci`, `make check`, an npm `ci` script,
  `make check`…). Run all of it locally before pushing — tests, lint, type check, security scan,
  schema drift, contract checks, build — and fix what fails. Do not rely on remote CI being up.
  While iterating, use the project's diff-scoped gate when it has one (same checks, scoped to
  the change); the full gate runs once, on the final state (pre-pr-check, §5).
- If a step cannot run in your environment, say which and why; do not report it as passing.
- Verification follows the **testing** skill: every test seen red, a break-the-code check on
  the key rules, production-shaped data, and — for anything a user sees — the viewport matrix and
  screenshots you opened. The PR carries its "Test evidence" table, with the "not verified" rows.
- For performance-relevant changes, measure on realistic volume and put the numbers in the PR.
- For UI, run the app and try the flow for each affected role at a laptop width and on mobile.
- For a mobile app, run what works without a device: unit / component tests, type check, lint,
  `npx expo install --check`, `npx expo-doctor`, a production bundle export for both platforms
  (`npx expo export`), the resolved public config, and a fingerprint comparison with the base to
  know whether the change needs a store build. Flows on a simulator or device (screen readers,
  keyboard, push, links, offline) usually cannot run in a cloud container: list them in the PR as
  "needs a device", never as passed.

## 5. Review yourself before anyone else does

- When the change is complete, run the **pre-pr-check** skill: the local gate, `/code-review`,
  `/security-review` (when the change touches auth, input handling, files, external calls or
  personal data), the project and topic checklists on the changed files, and cheap probes added as
  tests. It produces the "Pre-PR check" section for the PR description.
- Re-read the diff as an adversary as well: what input, role, race or failure would break this?
- Fix what you find before pushing. One validated push beats three speculative ones.

## 6. Hand over honestly

- Update the plan / status docs the project keeps (status row, details, discovered items).
- PR description: what changed and why, how it was verified (commands and results), the
  "Pre-PR check" section, what was not done and why, follow-ups discovered. Link the sibling PR in multi-repo changes and state merge
  order (backend first when the frontend depends on a new contract).
- Never skip, disable or loosen a test or check to get green; never claim a check passed that you
  did not run.
- The full **feature-judge** runs on the open PR, before merge, so its findings land in the same
  PR. Say in the PR description that it is ready for the judge.
