# Triangulation — code vs. PR description vs. ticket AC

Three sources claim to describe the same change. **Any two of them disagreeing is a defect**, and
which two disagree tells you what kind. Most reviews check only one edge (does the code do the
AC?) and miss the two that actually let bad work merge.

```
              ticket AC
             /         \
    (5)(6)  /           \  (1)(2)
           /             \
  PR description ——————— code
                (3)(4)
```

## Read all three, properly

**Ticket** (Atlassian Rovo MCP: `getAccessibleAtlassianResources` → `cloudId`, then
`getJiraIssue`). Read the **description, the AC field, every comment, linked issues, and the
parent/epic**. AC are routinely amended in comments *after* the description was written — a comment
saying "we decided to drop the offline case" is **authoritative** and overrides the description.
Not an edge case: on one reviewed PR the only real AC lived in a comment posted 21 minutes before
merge, and grading against the stale description would have produced a false blocker. Grading against the stale description is a self-inflicted false finding.

If Jira isn't authorized in this session: say so **once**, ask for the AC to be pasted, and stop.
Never invent AC. Never silently substitute your own idea of what the ticket should have said.

**PR description** — `gh pr view <n> --json title,body,headRefName,files`. The **title counts as
description**. So do checked boxes in a template, "Testing" / "How to verify" sections, and any
"out of scope" / "follow-up" notes. Those notes are load-bearing: an AC the author *explicitly
deferred in writing* is ⚪, not 🔴.

**Code** — the canonical file list at the PR's revision, read via `git show <HEAD SHA>:<path>`,
using the sha the orchestrator resolved. **Never `FETCH_HEAD`** — it is a single mutable ref, and a
concurrent stage's fetch silently repoints it.

## Number the AC, then build the truth table

Rewrite the AC atomically as `AC-1…n`, splitting compounds ("uploads and sees a confirmation" →
two). Keep the ticket's wording in quotes. Track implied-but-unstated requirements separately as
`IMP-1…n` (a new screen implies loading + error states; a new mutation implies auth) — graded
softly and reported as *ticket* gaps, not PR defects.

The deliverable is one table. This is the artifact that makes the whole review land:

| # | Ticket says | PR description says | Code does | Verdict |
|---|---|---|---|---|
| AC-1 | "tech can retry a failed upload" | "adds retry with backoff" | `UploadQueue.ts:142` retries 3x, no backoff | 🟡 drift |
| AC-2 | "shows an error toast on final failure" | *(silent)* | not implemented | 🔴 missing, undisclosed |
| — | *(no AC)* | *(silent)* | `<ci config>` `retryCount: 1 → 5` | 🔴 undisclosed test-masking |

Cite a `file:line` you actually read for every "Code does" cell. `*(silent)*` is a finding in
itself, not a blank.

## The six directions

**(1) AC → code** — is each AC implemented? Search by *behavior*, not filename: grep the strings,
event names, flags, mutations, and props the AC implies, then read the surrounding function and
confirm it happens **on the path the user actually takes**. `PhotoUpload.tsx` existing is not
evidence that upload errors are handled.
Verdicts: ✅ implemented · 🟡 partial (happy path only, one platform, missing the error/empty/
permission half) · 🔴 missing (and you looked) · ⚪ elsewhere (parent PR, another repo, already on
`develop`, behind a flag — **say where, with a ref**) · ❓ not statically verifiable (animation
feel, third-party SDK, device thermals — say what to check manually).

**(2) code → AC** — code doing things no AC asked for. Scope creep. Usually 🟠: it's untested
against any stated requirement and nobody agreed to the risk. An obviously-safe drive-by cleanup
is 🟡.

**(3) PR description → code** — **the highest-value edge, and the one nearly everyone skips.**
The description asserts behavior the code doesn't have. This defeats every downstream reader: the
approver, QA sign-off, the release notes, and the next person to debug it. Treat a false claim in
the PR body as 🔴 even when the underlying code is fine — the artifact that will be trusted is
wrong. Check every verb in the body against code: "adds retry", "handles offline", "fixes the
race", "no behavior change", "covered by tests".

**(4) code → PR description** — changes the description never mentions. The silent-change class,
and the reason a diff gets rubber-stamped:
- a test deleted, skipped, `@wip`-tagged, or its assertion loosened
- a timeout widened, a retry count raised, `specFileRetries` bumped
- a feature flag default flipped, or an env/config value changed
- a dependency bump, a lockfile change, a generated file hand-edited
- a schema change, a migration, a permission or entitlement added
Any of these unmentioned is 🔴 or 🟠 on disclosure grounds *independent* of whether the change
itself is correct.

**(5) AC → PR description** — an AC the description never claims and never defers. Either the
author doesn't know it's in the ticket, or knows and left the ticket looking complete. Say which
by checking whether the code implements it: implemented-but-unclaimed is 🟡 (bad bookkeeping);
absent-and-unclaimed is 🔴 (the ticket will close unmet).

**(6) PR description → AC** — the description promises work the ticket never asked for. Either
the ticket is stale (fix the ticket) or the work is unticketed (🟠 — it ships with no AC, so
nothing defines "correct" for it, and QA has nothing to verify against).

## Severity bands for mismatches

- 🔴 **BLOCKER** — PR body asserts behavior the code lacks · AC missing while the PR claims
  completion · test weakened/removed/skipped with no mention in the body · flag default or config
  flipped silently.
- 🟠 **MAJOR** — undisclosed real change · scope creep with no AC · AC partial but described as
  done · unticketed feature work.
- 🟡 **MINOR** — wording drift where behavior matches intent · implemented but unclaimed · stale
  ticket wording · obviously-safe drive-by.
- ⚪ **NOTE** — AC satisfied elsewhere (with the ref) · explicitly deferred in writing · ticket
  gap surfaced as `IMP-n`.

## Two failure modes worse than a missed nit

- **Calling an AC covered because the diff mentions the right words.** Trace the path or don't
  claim it.
- **Calling an AC missing when it's implemented somewhere you didn't look** — a shared hook, a
  parent PR in the same epic, the backend repo, behind a flag. Search before you accuse; ⚪ and 🔴
  are not close together.

If the AC are too vague to grade ("works as expected", no expected result), say so plainly, grade
what you can, and point at `/story-gap-analyzer` for the ticket-side fix rather than duplicating
that analysis here.
