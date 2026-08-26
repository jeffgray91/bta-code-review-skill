# Stage 0 — repo reconnaissance

BTA reviews **any PR in any repo**. Nothing about the stack, the branch names, the test layout, or
the merge gates may be assumed. This stage discovers them, and its output is the context every
later stage is given. Skipping it is how a review invents a convention the repo doesn't have and
misses the one it does.

Order: **profile first** (cheap, exact), then discovery for whatever the profile doesn't cover.

## 0. Load the repo profile if one exists

`references/profiles/<repo-slug>.md` — a distilled profile for a repo BTA has reviewed before:
verified paths, real commands, known defect classes, past false findings. `<repo-slug>` is the
lowercased repo name (`MyProject` → `myproject.md`). `EXAMPLE.md` is a fill-in template.

```bash
ls <SKILL DIR>/references/profiles/
```
`<SKILL DIR>` is the path from the `Base directory for this skill:` line in the skill's invocation.
**Never hardcode a home directory** — this skill is portable. The skill-dir env var
(CLAUDE_SKILL_DIR, in shell-substitution form) is unset outside the orchestrator's own session and
gets substituted at skill-load time when written in prose, so it cannot serve this purpose.

A profile is **verified fact, not a guess** — prefer it over re-deriving. Re-verify only a claim a
finding actually depends on. If no profile exists, run full discovery below and **write one at the
end of the review** (see "Leave the profile better").

## 1. Identity and base branch

```bash
gh repo view --json nameWithOwner,defaultBranchRef,primaryLanguage,languages,description
```
The **default branch is discovered, never assumed** — `main`, `master`, `develop`, and `trunk` are
all live in the wild, and a `git diff --merge-base origin/develop` against a repo whose base is
`main` silently produces a garbage diff. For a PR, the base that matters is the PR's own:
```bash
gh pr view <n> --json baseRefName,headRefName,headRefOid,title,body,files,url,isDraft
```
A PR stacked on another unmerged branch has a base that is *not* the default branch — anything
implemented in the parent is ⚪ elsewhere, not 🔴 missing.

## 2. Freshness — and what else is already out there

Two questions, and a finding is not safe to ship until both are answered. **A stale base fabricates
findings, and an unchecked in-flight fix publishes one that's already handled.** Both waste the
author's time worse than a missed nit.

### Is the base current, and is this branch behind it?

```bash
git fetch --all --prune
# does the local ref match what GitHub actually has?
git rev-parse origin/<base>
gh api repos/<owner>/<repo>/commits/<base> --jq .sha
# how far apart are they?
git rev-list --left-right --count origin/<base>...HEAD    # behind<TAB>ahead
gh pr view <n> --json mergeable,mergeStateStatus,baseRefName,baseRefOid
```

- **Local ref ≠ GitHub sha → your diff is wrong.** Re-fetch, or use `gh pr diff` (which always
  diffs against GitHub's current base) and re-scope before reviewing anything.
- **The tell:** a diff far larger than the change description implies ("small fix" → 200 files) is
  a stale base, not a big PR. Stop; do not review the phantom files.
- **Branch behind base** (`behind` > 0): every finding must be checked against what landed in
  between. `mergeStateStatus` of `BEHIND` or `DIRTY` is itself worth reporting — the author needs
  to rebase before any of this can be trusted.

### Did something already fix it?

```bash
BP=$(git merge-base origin/<base> HEAD)
# what landed on base since this branch forked, touching the same files?
git log --oneline "$BP..origin/<base>" -- <changed paths>
# open PRs touching the same files
gh pr list --state open --json number,title,headRefName,files   --jq '.[] | select(.files[].path | IN($paths[]))'   # or list and eyeball the overlap
# recently merged work in the same area
gh pr list --state merged --limit 30 --json number,title,mergedAt,files
# and search by the symbol the finding is about
gh pr list --search "<symbol or filename>" --state all --json number,title,state,url
```

Classify what you find — the label changes the verdict, so get it right:

| Situation | Verdict | What to tell the author |
|---|---|---|
| Already fixed **on base**, branch just hasn't rebased | ⚪ NOTE + 🟡 rebase | Don't report the bug. Report the stale branch, with the commit that fixed it. |
| Fixed in the **parent** of a stacked PR | ⚪ elsewhere | Cite the parent PR. Not a defect here. |
| An **open** PR claims to fix it, not merged | ⚪ NOTE, keep the finding | Cite the PR number. If this merges first, the bug ships — say so explicitly. |
| Fixed in **another repo** (shared schema/contract) | ⚪ NOTE, unverified | Name the repo and contract; say you could not read it. |
| Nothing out there | finding stands | — |

Also check the **unreleased window** where the repo has one: work merged to the integration branch
but not yet in a release behaves as "fixed in code, still broken in production." Say which of the
two a finding refers to — they have different urgency and different audiences. A repo profile
records how that window is expressed for that repo.

Never let this check *soften* a finding into vagueness. It has exactly two outcomes: the finding is
**reclassified with a citation**, or it **stands as written**.

## 3. House rules

Read whichever of these exist, in this order — they override your defaults and your habits:
`CLAUDE.md`, `AGENTS.md`, `.claude/CLAUDE.md`, `CONTRIBUTING.md`, `.cursorrules`,
`.github/pull_request_template.md`, `docs/` entries the first two point at.

```bash
ls CLAUDE.md AGENTS.md CONTRIBUTING.md .cursorrules .github/pull_request_template.md 2>/dev/null
```

A rule stated here is enforceable in review ("use the theme file", "never edit generated types",
"no `any`"). A rule *you* believe but the repo never states is **not** a finding — it's a NOTE at
most. This is the main guard against importing another repo's conventions.

## 4. Stack, package manager, and the real commands

Don't guess the runner from the language. Find the declared scripts:

```bash
ls package.json pyproject.toml Cargo.toml go.mod build.gradle pom.xml Gemfile Makefile 2>/dev/null
# JS/TS: the authoritative script list
python3 -c "import json;[print(k,'=',v) for k,v in json.load(open('package.json'))['scripts'].items()]"
# lockfile decides the package manager — never assume npm
ls yarn.lock package-lock.json pnpm-lock.yaml bun.lockb 2>/dev/null
```

Identify and write down: the **lint** command, the **typecheck/build** command, the **unit test**
command, any **integration** command, the **E2E** command, and any aggregate gate (`verify`,
`check`, `ci`). Note the config file locations — a jest/pytest/vitest config in a subdirectory is
common and a review that cites the wrong config is wrong.

## 5. Find the test tiers — all of them

Do not assume a tier exists, and do not assume it doesn't.

```bash
# unit: the dominant convention in this repo, by count
for p in '__tests__' 'test' 'tests' 'spec'; do printf '%s: ' "$p"; \
  find . -path ./node_modules -prune -o -type d -name "$p" -print 2>/dev/null | wc -l; done
find . -path ./node_modules -prune -o \( -name '*.test.*' -o -name '*.spec.*' -o -name 'test_*.py' \) -print 2>/dev/null | wc -l
# separate test packages / suites (very common: its own package.json + lockfile)
find . -maxdepth 2 -path ./node_modules -prune -o -type d \( -name '*e2e*' -o -name '*integration*' -o -name '*cypress*' -o -name '*playwright*' \) -print 2>/dev/null
# the frameworks actually installed
grep -oE '"(jest|vitest|mocha|@wdio/[a-z-]+|cypress|playwright|@testing-library/[a-z-]+|detox|appium|pytest|tavern)"' package.json 2>/dev/null | sort -u
```

For each tier found, record: **where** the tests live, **what framework and version**, **how to
run one file**, and **what it talks to** (pure mocks / a local server / real cloud infrastructure).
That last one sets severity: a suite that hits shared real infrastructure makes leaked test data
and order-dependence blockers rather than nits.

## 6. What actually gates the merge

```bash
ls .github/workflows/ 2>/dev/null && grep -rlE 'test|lint|e2e|typecheck' .github/workflows/ | head
gh pr checks <n> 2>/dev/null              # the real, current gates on this PR
```
Read the workflow that runs tests and note **which tiers CI actually runs** and which it doesn't.
A tier CI never runs is a different risk than one it gates on — say which. Also check for required
reviewers/CODEOWNERS on the changed paths:
```bash
[ -f .github/CODEOWNERS ] && grep -vE '^\s*(#|$)' .github/CODEOWNERS
```

## 7. Generated, vendored, and off-limits code

```bash
cat .gitignore | grep -vE '^\s*(#|$)' | head -40
grep -rl -e '@generated' -e 'DO NOT EDIT' -e 'Code generated by' --include='*' . 2>/dev/null | head
```
A diff that hand-edits generated output is a finding **and** the fix is to change the source and
regenerate — name the generator command. A diff inside vendored/third-party code is out of scope
unless the repo owns it.

## 8. Hand forward

Every later stage receives, explicitly: `owner/repo`, PR base and head sha, the canonical file
list, the discovered commands, the tier map (path + framework + what it talks to + CI-gated y/n),
the house-rule files that exist, the generated paths, and the profile path if one was loaded.
**Say in the report which of these you could not determine** — an unknown tier map means the
coverage findings are weaker, and the reader needs to know that.

## Leave the profile better

At the end of any review of a repo with no profile — or where recon corrected one — write
`references/profiles/<repo-slug>.md` containing only what you **verified**: identity and default
branch, the real commands, the tier map with paths, the merge gates, the generated paths, the house
rules that exist, and any defect class or **false finding** this review discovered. Cite `path:line`
for each. Keep it short and factual; a profile that guesses is worse than none, because the next
review will trust it.
