Read this when writing or reviewing backend tests (written for Rails + Minitest + MySQL; the
ideas carry to other stacks).

# Backend tests

## Which test for what

| Subject | Test | Assert |
|---|---|---|
| Service, state machine, calculator, query object | service / model test | result object, rows changed, error raised; literal expected values |
| Endpoint | request / flow test | status, body validated against the OpenAPI contract, rows, enqueued jobs; per role |
| Policy and scope | request test per role (and a policy test when the matrix is large) | the list shows exactly what the detail allows |
| Job | job test | what it does when performed; idempotent when run twice; ids only in arguments |
| Mailer / push / webhook out | service or job test | recipient set, once, after commit, right language; nothing on rollback |
| Migration / backfill | migration test or a rake-task test on old-shaped rows | old rows end valid; reversible or documented as not |
| Serializer | through the request test | numbers as numbers, nulls where the contract says, no extra fields |

## The matrices

- **Roles × actions × tenants.** Write the table first (every role, every action, own tenant /
  other tenant / no tenant selected, existing id / missing id), then generate the cases from it
  so a new role or action cannot be forgotten. State the expected status for each cell — 401, 403
  and 404 are different promises; an id from another tenant must answer the same as a missing one
  where the project says so.
- **States × transitions.** Every legal move once, every illegal move refused with the domain
  error and no side effect.
- **Parameters.** Missing, null, wrong type (object where a scalar is expected, array where an id
  is expected), too long, extra unpermitted keys — a 4xx with a code, never a 500.
- **Error codes.** Each documented error code is produced by a test and has its translation.

## Concurrency and repetition

- Double submit and client retry: the same request twice gives one record and the same answer
  (with the idempotency key where the API has one).
- Two actors on the same row: use two threads / connections or call the service twice around a
  lock to show the second one is refused or merged, not lost. Transactional tests hide other
  connections — a real race test needs committed data and its own cleanup.
- A unique index backs every "only one" rule; test the race path that hits the index, not only
  the validation.

## Time

- Use the project's calendar helper and `travel_to` in block form. For every "day", "today",
  "until", "after N days" rule test: one second before and after local midnight, the DST start
  and end days, month end and a leap day.
- Schedulers: the job run twice in the same window does the work once; run late (after downtime)
  does it once, not zero or many times.

## Data and volume

- Build records in the test; scope every count. Seed N rows for list endpoints and assert the
  query count does not grow with N (N+1), pagination is stable and the order has a tie-breaker.
- Old data: a row as it existed before the migration (nulls, old enum values, legacy JSON) goes
  through the new code.

## Side effects and transactions

- Assert what was enqueued (`assert_enqueued_with` — job, args, queue) and separately what the
  job does when performed. Wrap whole chains in `perform_enqueued_jobs` only for the one test
  that checks the chain.
- After-commit behaviour: the effect does not happen when the transaction rolls back.
- External HTTP is stubbed at the client boundary with the provider's real response shapes,
  including timeouts and 5xx; a test fails if an unstubbed request escapes.
- Files: stored where expected, removed on delete, nothing orphaned when the save fails.

## Contract

Every request test validates the response against the bundled OpenAPI spec; a new field,
status or error code is in the spec in the same change. The contract is the bridge that keeps the
frontend's mocks honest (SKILL.md §5).

## Checklist

- [ ] Role × action × tenant table written and covered; list mirrors detail.
- [ ] Illegal transitions and malformed parameters refused with codes, no 500.
- [ ] Twice / concurrent path covered where two requests can meet.
- [ ] Midnight / DST / month-end cases for date rules.
- [ ] Effects asserted (rows, jobs, mails, files) and absent on failure.
- [ ] Query count flat with volume; old-shaped rows handled.
- [ ] Responses validated against the contract.
