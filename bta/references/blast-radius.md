# Blast radius — what else this change breaks

The change is rarely where the breakage shows up. This sweep asks one question: **who else
depends on what this diff touched, and does it still hold for them?** It is not a code-quality
pass — it is a hunt for the second victim.

Two deliverables, both required:
1. **The impact table** — every consumer found, and whether you verified it survives.
2. **The regression set** — the specific test files, at whatever tier, and the manual checks that must run before
   this merges, derived from the consumers you found. Concrete paths, not "run the smoke suite".

## Build the consumer set

For **every** exported symbol, component, function, type, constant, route, test identifier, config
value, and schema field the diff changed, removed, or renamed, find its consumers. Adapt the
mechanics to the language — the shape is always "who imports the module" plus "who names the
symbol":

```bash
# who imports/requires/includes the module (adjust the syntax to the language)
grep -rn "<basename>" . --include='*.<ext>' | grep -E 'import|require|from|include|use '
# who names the symbol at all — widen, it may be re-exported or aliased
grep -rn "\b<symbolName>\b" . --include='*.<ext>'
```

Search **every tier**, not just production source: unit, integration, and end-to-end tests are
consumers too, and they are where renames break silently.

Trace **two levels out**, not one. A helper changed → its callers → what renders or invokes those.
Re-exports through a barrel/index/`__init__` module hide the real consumer from a single grep, and
dynamic dispatch (string keys, reflection, DI registration) hides it from all of them — note when a
consumer set can't be proven complete by grep alone.

## The high-yield consumer classes

Work this list against whatever the stack actually has — recon named the tiers, the generated
paths, and the frameworks; the repo profile (`references/profiles/<repo-slug>.md`) names the ones
that have actually broken before. Skip what doesn't exist; never stretch an item to fit.

- **Test-facing identifiers** — a test id, accessibility label, selector hook, or user-visible
  string that tests match on. Grep the **old** value across every test tier. This is the most common
  silent break in any repo with UI tests: nothing fails at the change, a spec fails later and
  elsewhere. Unchanged tests referencing a renamed identifier is 🔴.
- **Shared test helpers** — a step definition, page/screen object, factory, or fixture. Find every
  test using it; a "small fix" to a shared helper lands in every scenario that touches it.
- **Shared test configuration** — a base/inherited config file. Assume **repo-wide** impact until
  proven otherwise, and enumerate the configs that inherit it.
- **Schema / API / contract** — a GraphQL field, REST response shape, event name, queue message, or
  protobuf. Consumers include **other repos and services** you may not be able to read; name them
  and the contract, and say they're unverified rather than implying coverage.
- **Generated code's source** — changing the source requires regenerating; changing the output gets
  overwritten. Both directions are findings.
- **Persisted state** — store models, reducers, cached or serialized records, migrations. Judge the
  **upgrade** path for existing data, not just a fresh install.
- **Routing / navigation / entry points** — deep links, cold-start paths, notification payloads,
  redirects, and every other caller of the changed route.
- **Feature flags and configuration keys** — every read site, plus how the value differs per
  environment. A flag that reads true can still serve the off value if the platform has
  prerequisites.
- **Platform-conditional and native code** — build files, dependency manifests, permissions,
  entitlements. A fix for one platform regressing the other is the classic version of this finding.
- **Design tokens / shared styles / i18n strings** — a token's *meaning* changing is worse than a
  hardcoded value, because every consumer silently shifts.
- **Background and unattended work** — queues, uploads, schedulers, retries, telemetry. These run
  when nobody is watching, so breakage surfaces as a support ticket, not a failed test.
- **Shared components whose behavior changed** (not just appearance) — enumerate the consuming
  screens/pages **by name**. "It's used in a few places" is not an answer.

## The two patterns worth hunting on purpose

- **Partial fix.** If the diff fixes a defect *class*, grep for the same pattern elsewhere. One
  shared helper fixed while three copy-pasted siblings still carry the bug is a partial fix —
  report the unfixed siblings with paths. This is the highest-value finding this stage produces.
- **Stale references to a removed or renamed thing.** The old name still live in strings,
  snapshots, fixtures, docs, CI workflow files, scripts, or test scenario text — every place a
  compiler or type-checker never looks. `grep -rn "<oldName>" .` (excluding dependency directories)
  and read the hits.

## Grade each consumer

| Consumer (`path:line`) | How it depends | Still holds? | Risk |
|---|---|---|---|

- **Still holds** must be one of: ✅ verified (you read it and the contract survives) · 🔴 broken
  (say how, with the input) · ❓ runtime-only (say what to run). **"Probably fine" is not a value.**
- An unenumerated consumer class is itself the finding — say which grep you couldn't complete and
  why, rather than implying coverage you don't have.
- Cross-repo consumers you cannot read from here: name the repo and the contract, and say it's
  unverified. Naming the gap is the deliverable.

Then the **regression set**: the exact test files — at whatever tier — that traverse the changed
code, as paths, plus any manual check for the ❓ rows. Never "run the smoke suite". Prove them
locally before dispatching CI; a targeted local run is cheap, and an expensive suite fired into a
degraded environment buys no signal.
