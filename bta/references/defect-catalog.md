# Defect catalog — cross-repo

Defect classes that hold in **any** repo. A **hunting list, not a checklist**: an item here still
needs evidence at a `path:line` before it becomes a finding, and an item that doesn't apply to this
stack is silently skipped, never stretched to fit.

**Load the repo profile too** — `references/profiles/<repo-slug>.md`, if one exists. It carries the
verified paths, real commands, and defect classes *this* repo actually produces, and it outranks
anything general here. Where no profile exists, recon (`references/recon.md`) discovers the
equivalents and writes one at the end.

**End-to-end test code is out of BTA's remit** — read as the behavioral spec, never graded. Every
test item below applies to the **unit and integration** tests BTA reviews. A raised `specFileRetries`,
a widened E2E timeout, or a reworked E2E step is noted and handed to `/qa-cr`, never scored.

## Tests that don't do their job

- **Weakening instead of fixing.** A widened timeout, a loosened or deleted assertion, a `.skip` /
  `.only` / `@wip` / `xit`, a bare `try/catch` around a failing step, a raised retry count. 🔴
  unless the diff proves the original assertion was genuinely wrong.
- **A test that cannot fail.** Mocks the unit under test, asserts on the mock rather than the
  behavior, or exercises the subject with inputs that never reach the changed branch. Worse than no
  test: it manufactures confidence and gets cited as coverage. Two tests for it — *"would this fail
  if the production change were reverted?"* and *"name a one-line mutation that survives it"*. If
  the answer is no / yes, that is the finding, and the mutation is the correction.
- **Assertions that cannot fail or barely can.** `expect(async () => …).not.toThrow()` (an async
  arrow never throws synchronously); vacuous matchers (`toBeDefined`, `toBeTruthy`,
  `toHaveBeenCalled` instead of exact arguments); an expected value computed by the code under test;
  a snapshot regenerated to match the new behavior; assertions inside a callback the happy path never
  reaches, with no `expect.assertions(n)`.
- **`it.only` / `.skip` / `xit`.** `only` **silently skips every sibling in the file** — it hides
  passing *and* failing tests, and reads as green.
- **A duplicate of a test that already passes at the base revision**, claimed as new coverage.
- **No test for changed behavior**, where the repo's own convention is to have one. Name the file
  that should hold it.
- **A test no CI lane selects.** A new or renamed test file that the gating lane's spec list, tag
  expression, or exclude list does not select never runs — the change ships unverified and nothing
  fails. Read the lane's actual selector, not the suite's directory. A hand-maintained literal spec
  list also rots: check it against the filesystem.
- **Wrong tier.** Pure logic covered only by a slow end-to-end scenario; a real network/storage path
  covered only by a mocked unit test. Both are findings — say which tier it belongs in.
- **Non-determinism:** real clock, real `Date`/`now()`, real network, real filesystem, random data,
  hardcoded ports, leaked state between tests, order dependence. Order dependence and leaked data
  escalate to 🔴 when the suite runs serially against **shared real infrastructure**.
- **Resource leaks in tests** — open handles, un-torn-down listeners/subscriptions/timers. These
  hang CI rather than fail it, which reads as a timeout of unknown cause.
- **Secrets, credentials, tokens, or real customer data** in code, fixtures, or config. 🔴 always.

## Interaction-based tests you *do* review (unit / integration)

- **Asserting presence instead of the state change.** "The element rendered" is not "the action
  worked." The assertion must fail if the behavior regresses.
- An **interaction fired before the subject is ready** — not awaited, not flushed, not settled. It
  silently does nothing and the test still passes.
- **Fixed sleeps** standing in for a condition wait.
- **Brittle matching** — index-into-a-list, positional queries, or copy/translation-dependent text
  where a stable identifier exists.

## Correctness

- **Async:** an unawaited promise, a floating `.then`, a fire-and-forget on a path whose result is
  needed, a race between initialization and first use.
- **Swallowed errors** — caught, logged, and execution continues on a path where the caller needs
  to know. Empty `catch` with no *why* comment.
- **Absence handled by silencing it:** optional chaining or a default that hides a genuinely
  impossible/invalid state instead of surfacing it.
- **Persisted or serialized shape changed with no migration** — renamed/removed field, changed enum.
  Judge the **upgrade** path for existing installs and stored records, not just a fresh start.
- **Contract/API change consumed elsewhere** — a signature, response shape, or event name that other
  callers, other services, or other repos depend on. Backward compatibility is the question.
- **Unbounded work:** N+1 queries, a loop over an unbounded collection, a fetch with no pagination
  or limit, retry with no ceiling or backoff.
- **Boundary and locale:** empty/one/many, timezone, DST, float money, encoding, sort stability.
- **Platform divergence** — a fix written for one platform/browser/OS that regresses another. Check
  both, always, when the change touches platform-conditional code.
- **Concurrency on shared state** where the runtime allows it.

## Hygiene the repo can actually enforce

- **Hand-edits to generated code.** The fix is to change the source and rerun the generator — name
  the command. Recon lists the generated paths.
- **Type escapes** where the repo declares strictness: `any`, non-null assertions, `@ts-ignore`,
  unchecked casts.
- **Duplication of something that already exists** — a helper, hook, token, or constant. Reuse is a
  finding only if you found the existing one; cite it.
- **Comment bloat.** Few comments, each a non-obvious *why*; the code and the name already show
  *what*. Cut narration, restatement, and fat prose docblocks. Check the ratio:
  `git diff <base> | grep -cE "^\+\s*(//|#|\*|/\*)"` against added lines — much over ~15% is a
  finding.
- **A rule you believe that the repo never states** is a NOTE at most, never a blocker. House rules
  come from the repo's own `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md`, not from another repo's
  conventions.

## Process

- The repo's own merge gate (lint + typecheck + unit, or whatever recon found) must have passed. A
  diff that hasn't cleared it isn't reviewable — say so rather than reviewing around it.
- Expensive suites (device farms, real-infrastructure integration runs) get validated cheaply and
  locally first, and never dispatched into a known-degraded environment.
