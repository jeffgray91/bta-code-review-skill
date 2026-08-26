# BTA — "belt to ass"

A disciplinarian code-review skill for Claude Code. It reviews a PR in **any GitHub repo** by
scouting the repo's own conventions first, then running a five-reviewer agent chain whose last stage
exists to delete the other four's false positives.

Findings land as corrections, not suggestions. A clean diff gets "clean — here's what I checked, and
here's what I could not check," which is a valid verdict; the skill is explicitly forbidden from
manufacturing findings to look thorough.

## Requirements

- **`git` and the `gh` CLI, authenticated.** GitHub-hosted repos only — there is no GitLab/Bitbucket path.
- **Subagents.** The chain spawns four concurrent reviewers plus a synthesizer. Invoking the skill is
  what authorizes that; nothing is authorized beyond the review you invoked.
- **Optional:** an issue-tracker MCP connector (Jira, Linear, …) for the ticket vertex. Without one,
  triangulation runs on two vertices and says so. Never invents acceptance criteria.
- **Optional sibling skills:** `qa-cr` (E2E/test-automation code review) and `story-gap-analyzer`
  (ticket refinement) — BTA only ever *hands off* to these. If absent, it names what to look at
  instead and does not block. `code-review` is built in and stage 1 uses it.

## Install

Download the repo (green **Code → Download ZIP** button, or clone it), then copy the `bta`
directory into your user-level skills folder so it loads in every project:

```bash
git clone https://github.com/jeffgray91/bta-code-review-skill.git
cp -R bta-code-review-skill/bta ~/.claude/skills/
```

Restart any open editor window. Confirm with `/bta` — it should appear in the skill list.

## Usage

```
/bta 4531                      # a PR number
/bta 4531 VNX-1234             # PR + ticket, for the AC triangulation
/bta https://github.com/o/r/pull/12
/bta                           # the current branch / working diff
/bta 4531 --stage qa           # one stage only
/bta 4531 --solo               # no fan-out; trivial mechanical diffs only
```

Read-only by default: no edits, commits, pushes, or PR/Jira comments. The one sanctioned exception
is a mutation run to measure whether a test can actually fail — allowed only on files with no
uncommitted work, restored and *proven* restored afterward.

## How it works

| Stage | Does |
|---|---|
| **0 Recon** | Loads the repo profile if one exists, then discovers what it doesn't: default branch, house rules, real commands, the test-tier map, merge gates, generated paths — plus base freshness and any in-flight work that already fixes things. Assumes nothing. |
| **1 Dev** | Correctness, architecture, reuse, immediate callers. Invokes `code-review` against an explicit revision. |
| **2 QA** | Reads the **existing** E2E suite at the base revision as the spec of how the app must behave, then reviews the unit and integration tiers — including whether those tests **can actually fail** (revert test, named surviving mutation). Never grades E2E test code. |
| **3 Triangulation** | Code ↔ PR description ↔ ticket AC, six directions. A false claim in the PR body is a blocker even when the code is fine. Produces a *Ticket says / PR says / Code does* truth table. |
| **4 Blast radius** | Downstream consumers two levels out, partial fixes (the same bug left unfixed in sibling code), stale references. Produces the regression set. |
| **5 Synthesis** | Reviews stages 1–4's *output*, not the diff. Reproduces every cited `path:line` and **deletes** what it can't reproduce. Checks each survivor against in-flight work. Issues the verdict. |

Stages 1–4 run concurrently. Stops before fan-out on an empty diff or a head that doesn't build.

## Repo profiles — the part that makes it better over time

`references/profiles/<repo-slug>.md` is accumulated **verified** knowledge of one repo: real commands,
the tier map, generated paths, the defect classes that repo actually produces, and past false
findings. It outranks the generic cross-repo catalog.

Recon writes one at the end of any review of a repo that had none. **A profile that guesses is worse
than none**, because the next review will trust it — every line should be something a command
confirmed, ideally with a `path:line`.

`EXAMPLE.md` is a fill-in template showing the expected shape.

## Honest limits

Exercised on three live PRs in one repo (React Native / TypeScript). What has **not** run yet:

- **Stage 5 as an actual subagent** — synthesis was done inline in all three trials.
- **A repo with no profile.** The recon-writes-a-profile path is unproven, and it's the mechanism
  that makes this useful outside the repo it was built in.
- `--stage` / `--solo`, the working-tree/no-PR path, the mutation-run guardrails, and any non-JS repo.

Treat the first review of a new repo as something to read skeptically, and check the profile it writes.
