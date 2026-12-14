---
date: 2026-12-14
repository: rpa
git_commit: df75f0c8e1713dba9cfb25f331ecbc4096b6b6a7
branch: fix/test-plan-filename
status: approved
---

# Remove Dead Weight From the rpa Plugin (3.0.0) Implementation Plan

## Overview

The plugin still ships material that no workflow uses: the eval harness of a
pilot the owner closed in August (30,006 lines, installed with every copy of
the plugin and executed by CI on every pull request), two agents nothing
references, two alias commands whose skills replaced them, a CI job that
repeats steps a required job already runs, and prose that names commands
which no longer exist. This change deletes that material and releases the
result as 3.0.0.

It is the first step of a cross-repository clean-up prompted by two
articles on over-structured agent harnesses (see References). It contains
only removals that need no measurement to justify. Everything that needs a
measurement, a rewrite, or an owner decision is listed under
`## Follow-up Issues`, including the `dev-agent` work.

## Desired End State

A fresh install of the plugin contains the research artifact validator and
its fixtures but none of the pilot harness. CI runs the docs gate once, inside
a job branch protection requires, and no CI step touches removed code. The
agent list offers 26 agents and the command list 8 commands. The manifests
say 3.0.0 and the README says what was removed and what to use instead.
`dev-agent`, which pins the plugin at 2.4.0, is unaffected until it moves its
pin, and nothing it requires is gone.

## Obligations

- **O-1** — Under `plugins/rpa/skills/research-codebase/evals/` only `public/validate_artifact.py` and the ten `public/fixtures/artifact-*.md` files remain tracked — verified by the Phase 1 file-listing criteria.
- **O-2** — The research artifact contract stays an executable, fixture-proven gate: the docs validator passes on the repository and its self-test still catches all 59 negative cases — verified by the docs-gate criteria in every phase.
- **O-3** — No CI step invokes removed code, and the workflow's job keys that branch protection requires (`lint`, `unit`, `integration`, `e2e`, `coverage`) keep their names — verified by the Phase 1 workflow grep and the Phase 3 job-key criterion.
- **O-4** — The docs gate runs in exactly one CI job, and that job is `unit` — verified by the Phase 3 job-key and invocation-count criteria.
- **O-5** — The agents `parallel-worker` and `code-analyzer` and the commands `implement_plan` and `test_suite` are not shipped, and neither the plugin tree nor the README's command table and directory tree present them as available — verified by the Phase 2 criteria.
- **O-6** — The release that removes the aliases is a major version: both manifests say `3.0.0` and the README has a `Changes in 3.0.0` entry naming each removal and its replacement — verified by the Phase 3 version and changelog criteria.
- **O-7** — Everything `dev-agent` requires of the plugin still exists: its five required paths and the skill or command behind each `/rpa:` token it invokes — verified by the Phase 2 path criterion.
- **O-8** — No plugin document or README names a slash command that does not exist under its current name — verified by the Phase 2 stale-name grep.

## What We're NOT Doing

- Not removing the five debt-scan agents (`dependency-auditor`, `debt-scanner`, `architecture-guard`, `docs-auditor`, `config-auditor`). They are the agents `/tech-debt-sweep` selects by description (A-2).
- Not rewriting `/refactor`, the test-suite agent fleet, the legacy commands, `/validate_plan`, the TDD evidence kernel, or the Stop hooks. Those are follow-ups.
- Not touching root `AGENTS.md`, `CLAUDE.md`, or `.github/workflows/codex-review-window.yml`. The owner declined moving rpa to the reusable gate and the v2 fleet policy (2026-12-14); the inline gate stays. It passes advisorily when no Codex formal review exists on this or the ten most recent pull requests within seven days, which is the usual case here because a clean Codex verdict arrives as a comment, not a review.
- Not removing or renaming the `lint`, `e2e`, `coverage`, or `integration` jobs, although they do nothing in this repository: their names are required contexts.
- Not moving `validate_artifact.py`, the TDD session-log fixtures, or the one-pager fixtures.
- Not editing historical documents under `thoughts/` that name removed files.
- Not changing anything in `dev-agent` or `codex-review-gate`.

## Decisions and Assumptions

- **A-1** (decided by user, 2026-12-14) — The release is 3.0.0 rather than 2.5.0. Both alias files and the README promise the aliases for the whole 2.x line (`plugins/rpa/commands/implement_plan.md:8-10`, `plugins/rpa/commands/test_suite.md:9-11`, `README.md:47-48`, `README.md:79-80`), so removing them inside 2.x would break a stated guarantee.
- **A-2** (derived from repository) — Only two agents are dead. `/tech-debt-sweep` tells the model to "use specialized read-only agents for independent, sizeable tracks" and names six tracks that match the five debt agents and `god-module-finder` one to one (`plugins/rpa/skills/tech-debt-sweep/SKILL.md:47-53`); the README presents them as its support fleet (`README.md:134`, `README.md:368-378`); `docs/conventions.md:279` assigns `docs-auditor` a duty. `parallel-worker` and `code-analyzer` appear only in the README directory tree (`README.md:242`, `README.md:247`).
- **A-3** (derived from repository) — `validate_artifact.py` and its fixtures stay where they are. `scripts/validate_docs.py:553-657` binds that path and each of the ten fixture names; two skills name it (`plugins/rpa/skills/research-codebase/SKILL.md:139`, `plugins/rpa/skills/enhance-research/SKILL.md:102`). The validator imports only the standard library (`validate_artifact.py:31-34`), so it does not need the rest of the harness.
- **A-4** (derived from repository) — The harness has no remaining consumer. The pilot was closed by owner decision on 2026-08-03 (`thoughts/shared/research/2026-08-01-thinking-model-modernization-pilot-results.md:18-22`, `docs/conventions.md:3-9`); the only callers are two CI steps (`.github/workflows/ci.yml:81-88`); its last commit is `e508ef7` (2026-08-30).
- **A-5** (derived from repository) — The docs gate stays in `unit`, and the separate `docs-validate` job goes. Job keys are the required contexts (`.github/workflows/ci.yml:9-19`); branch protection on `master` requires `lint`, `unit`, `integration`, `e2e`, `coverage`, `codex-review-window` (GitHub API, read 2026-12-14) and does not list `docs-validate`.
- **A-6** (derived from repository) — `dev-agent` is unaffected until it adopts the release. At `dev-agent` master `3c0a40e` it pins this plugin by commit and content digest (`container/rpa-plugin.lock`: ref `f7f5b8d`, 2.4.0), requires five paths (`scripts/rpa_plugin_contract.py:26-32`), and invokes `/rpa:create-plan`, `/rpa:create-test-plan`, `/rpa:tdd`, `/rpa:implement-plan`, `/rpa:validate_plan`. None of that is removed here.
- **A-7** (assumed) — Documents under `thoughts/` are history and keep naming files that no longer exist. None of them links to a removed file: the docs validator passes after the deletion (see Testing Strategy).

## Current State Analysis

The checkout is `df75f0c` on `fix/test-plan-filename`; its tree is identical
to `origin/master` at `670d936` (2.4.1, squash-merged as #26), so the work
starts from `master`.

### Key Discoveries

- The harness is 23 tracked files and 30,006 lines out of 34 files under `plugins/rpa/skills/research-codebase/evals/`; `preflight.py` alone is 11,270 lines and `runner.py` 9,232. It ships because everything under `plugins/rpa` is the installed plugin.
- CI executes it on every pull request: `Research eval preflight` (15-minute timeout) and `Frozen-install hash gate`, which is also the only reason `integration` checks out full history (`.github/workflows/ci.yml:66-70`, `.github/workflows/ci.yml:81-88`).
- The docs gate runs twice per CI run with the same pinned dependencies: inside `unit` (`.github/workflows/ci.yml:48-61`) and again in `docs-validate` (`.github/workflows/ci.yml:116-125`). Only `unit` gates merges.
- `scripts/validate_docs.py` checks relative links in every Markdown file of the repository, `thoughts/` included (`scripts/validate_docs.py:467-536`). A deletion that orphans a link fails the gate.
- `parallel-worker` describes executing work streams in a worktree but has no write tool (`plugins/rpa/agents/parallel-worker.md:1-8`), and the implementation kernel forbids parallel implementers (`plugins/rpa/skills/implement-plan/SKILL.md:85`, `plugins/rpa/skills/implement-plan/SKILL.md:157`). The README routes bug-finding to native `/code-review`, the job `code-analyzer` describes (`README.md:128`).
- Stale command names survive from before the skills were renamed: `/describe_pr` (`plugins/rpa/commands/validate_plan.md:209`), `/tech_debt_sweep` (`plugins/rpa/commands/tech_debt_trends.md:136`, `plugins/rpa/commands/refactor_candidates.md:270`), `/create_plan` and `/enhance_research` (`plugins/rpa/skills/research-codebase/SKILL.md:43`, `plugins/rpa/skills/research-codebase/references/artifact-contract.md:6`, `:102`), `/iterate_plan` and `/enhance_plan` (`plugins/rpa/skills/create-plan/SKILL.md:38`), `/create_plan` (`plugins/rpa/skills/create-plan/references/artifact-contract.md:3`), `/create_test_plan` (`plugins/rpa/skills/create-test-plan/references/artifact-contract.md:3`).
- Three of those files are digest-pinned by `dev-agent` (`commands/validate_plan.md` and the two artifact contracts). Their digests are recomputed when `dev-agent` adopts a release, so editing them here costs nothing extra (follow-up F-3).

## Implementation Approach

Delete first, then repair what named the deleted things, then release. Each
phase ends with the repository's own gates green, so the branch is mergeable
after any of them. The deletion was rehearsed on an export of `HEAD`: with the
harness, the two agents, and the two aliases removed and nothing else edited,
the docs validator, its self-test, and the four test scripts all pass. The
remaining edits are therefore about accuracy, not about keeping gates green.

## Phase 1: The pilot harness is gone and CI no longer runs it

### Overview

Removes the largest item and its only callers together, so no commit leaves CI
pointing at missing files.

### Changes Required

- `plugins/rpa/skills/research-codebase/evals/public/` — delete every tracked file except `validate_artifact.py` and `fixtures/artifact-*.md` (23 files, including `README.md`, `dev-set/`, and `subagent-model-live-probe-plugin/`).
- `.github/workflows/ci.yml` — `integration`: remove the `Research eval preflight` and `Frozen-install hash gate` steps, and the full-history checkout and Python setup that only they needed; the job and its name stay.
- `plugins/rpa/skills/research-codebase/SKILL.md` — verification table row `Artifact schema`: no longer claims enforcement by the eval harness.
- `plugins/rpa/skills/research-codebase/references/agent-contracts/README.md` — the sentence citing `pilot_registration.py` and `build_installs.py`: the historical adapters are in git history, not in a registered tree.

### Success Criteria

#### Automated Verification

- [x] `git ls-files plugins/rpa/skills/research-codebase/evals | wc -l` prints `11` (O-1)
- [x] `git ls-files plugins/rpa/skills/research-codebase/evals | grep -v -E 'public/(validate_artifact\.py|fixtures/artifact-[a-z-]+\.md)$'` prints nothing (O-1)
- [x] `grep -n "evals/public" .github/workflows/ci.yml` prints nothing (O-3)
- [x] `python3 scripts/validate_docs.py --root .` prints `docs validation OK` (O-2)
- [x] `python3 scripts/validate_docs.py --self-test` ends with `self-test OK: positive clean, 59 negative cases each caught by their check` (O-2)

---

## Phase 2: Dead agents, aliases, and stale names are gone

### Overview

Removes the unused entries from the lists every session loads, and corrects
the documents that named them or named commands that no longer exist.

### Changes Required

- `plugins/rpa/agents/parallel-worker.md`, `plugins/rpa/agents/code-analyzer.md` — delete.
- `plugins/rpa/commands/implement_plan.md`, `plugins/rpa/commands/test_suite.md` — delete.
- `plugins/rpa/docs/testing-patterns.md` — opening sentence: drop the alias remark.
- `README.md` — `Commands Overview` rows for `/implement-plan` and `/test-suite`, the `Directory Structure` tree, and `Command Details` for `/implement-plan`: no removed file or alias presented as available. The 2.3.0 and 2.4.0 changelog entries stay as written.
- The eight stale command names listed under Key Discoveries — each replaced by the current name, or removed where the command never existed (`/describe_pr`).

### Success Criteria

#### Automated Verification

- [x] `git ls-files 'plugins/rpa/agents/*.md' | wc -l` prints `26` and `git ls-files 'plugins/rpa/commands/*.md' | wc -l` prints `8` (O-5)
- [x] `git grep -nE "parallel-worker|code-analyzer|implement_plan|test_suite" -- plugins/rpa` prints nothing (O-5)
- [x] `grep -nE "implement_plan\.md|test_suite\.md|parallel-worker|code-analyzer" README.md` prints nothing, and `grep -c "remains a deprecated 2.x alias" README.md` prints `0` (O-5)
- [x] `grep -rnE "/(rpa:)?(describe_pr|create_plan|create_test_plan|enhance_plan|enhance_research|iterate_plan|tech_debt_sweep)\b" plugins/rpa README.md docs --include='*.md' --exclude-dir=fixtures` prints nothing (O-8)
- [x] `for p in commands/validate_plan.md skills/create-test-plan/SKILL.md skills/tdd/SKILL.md skills/tdd/scripts/evidence.py skills/tdd/scripts/validate_session_log.py skills/create-plan/SKILL.md skills/implement-plan/SKILL.md; do test -f plugins/rpa/$p || echo MISSING $p; done` prints nothing (O-7)
- [x] `python3 scripts/validate_docs.py --root .` prints `docs validation OK` (O-2)

---

## Phase 3: One docs gate, and the release is 3.0.0

### Overview

Removes the duplicate job once nothing else in the change depends on CI
layout, then stamps the version so the manifests and the README describe the
tree that ships.

### Changes Required

- `.github/workflows/ci.yml` — remove the `docs-validate` job; `unit` keeps its docs-validator steps, whose step name no longer refers to the removed job.
- `plugins/rpa/skills/research-codebase/SKILL.md` — verification table row `Kernel/docs hygiene`: names the `unit` job.
- `plugins/rpa/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` — version `3.0.0`.
- `README.md` — new `### Changes in 3.0.0` entry above 2.4.1: the removed harness, agents, and aliases, and the canonical `/rpa:implement-plan` and `/rpa:test-suite`.

### Success Criteria

#### Automated Verification

- [x] `python3 -c "import yaml;print(sorted(yaml.safe_load(open('.github/workflows/ci.yml'))['jobs']))"` prints `['coverage', 'e2e', 'integration', 'lint', 'unit']` (O-3, O-4)
- [x] `grep -c "validate_docs.py --root" .github/workflows/ci.yml` prints `1` (O-4)
- [x] `python3 -c "import json;print(json.load(open('plugins/rpa/.claude-plugin/plugin.json'))['version'], json.load(open('.claude-plugin/marketplace.json'))['plugins'][0]['version'])"` prints `3.0.0 3.0.0` (O-6)
- [x] `grep -n "^### Changes in 3.0.0" README.md` prints one line (O-6)
- [x] `python3 scripts/validate_docs.py --self-test` and `python3 scripts/validate_docs.py --root .` both succeed (O-2)
- [x] `python3 plugins/rpa/hooks/test_run_gate.py`, `python3 plugins/rpa/skills/tdd/scripts/test_evidence.py`, `python3 plugins/rpa/skills/tdd/scripts/test_validate_session_log.py`, and `python3 plugins/rpa/skills/one-pager/scripts/test_onepager.py` each exit 0 (O-2)

---

## Testing Strategy

No new tests. The obligations are carried by gates the repository already
has: the docs validator and its 59-case self-test (O-2), the four test
scripts `unit` runs, and the file-listing and grep criteria above (O-1, O-3
to O-8). The validator needs `pyyaml==6.0.2` and `markdown-it-py==3.0.0`, the
pins CI installs.

Rehearsal on an export of `HEAD` (2026-12-14), deletions only: docs
validation OK, self-test OK with 59 cases, all four test scripts OK.
`test_evidence.py` failed once in seven runs and passed on the same tree when
rerun; the failing case was not captured. Treat a single red `unit` on that
script as a rerun, and report it if it repeats.

## Performance Considerations

CI gets shorter: `integration` loses a step with a 15-minute timeout and a
full-history checkout, and one job disappears. The installed plugin loses
30,006 lines, and each session's agent and command lists lose two entries
apiece.

## Migration and Rollback

- **Users of the plugin**: `/rpa:implement_plan` and `/rpa:test_suite` stop resolving; `/rpa:implement-plan` and `/rpa:test-suite` have been canonical since 2.4.0 and 2.3.0. The README entry says so.
- **dev-agent**: no action; it pins 2.4.0 by commit and digest, and what it does about the plugin next is follow-up F-3.
- **Rollback**: revert the squash commit. Nothing outside the repository changes.

## References

- Request: this session's audit of `rpa`, `dev-agent`, and `codex-review-gate` against the two articles below.
- Lance Martin, "Unhobbling agent harnesses", 2026-12-08: <https://claude.dev/blog/unhobbling-agent-harnesses>
- Randal S. Olson, "The Superpowers plugin is probably making your AI coding agent worse", 2026-12-12: <https://randalolson.com/2026/12/12/superpowers-plugin-coding-agent>
- `docs/conventions.md` (v0.2.1) — the repository's own statement of the same principles.
- `scripts/validate_docs.py:539-657` (artifact-validator binding), `.github/workflows/ci.yml:34-125` (jobs).
- `dev-agent` evidence is as of master `3c0a40e` (2026-11-25); re-verify at the then-current checkout before a `dev-agent` plan relies on it.

## Follow-up Issues

F-1 and F-2 are independent and can start at once. F-3 follows F-1. F-5 is
an owner decision still open; it changes how F-1 and F-3 land (the frozen
policy-input procedure), not whether they do.

- **F-1 (dev-agent, decided by the owner 2026-12-14) — Remove the GitHub-issue pipeline and the Linear path; keep the pull-request path.** The five-session `agent-fix` chain (plan, test plan, TDD, implement, validate) has not run in production beyond the 2026-11-25 smoke, and `dev-agent`'s own design descriptor calls it "attached to the unused Linear path". The change removes its entry point, the stages and the TDD evidence freeze in `runner.py`, `DevAgentRunner` and the Linear helpers (including the stranded `hitl-plans` branch), their templates, tests, and invariants, and the policy-template text that describes the pipeline's durable artifacts or claims sessions start with `/autofix-pr`. `SessionProfile.CLAUDE_STRUCTURED` stays: it is bound into the qualification receipt. `runner.py` is a frozen policy input, so the change declares a pending digest and re-renders the descriptor lock; an incumbent-advance PR follows the deploy. The detailed plan belongs in `dev-agent`.
- **F-2 (dev-agent) — Remove the retired self-hosted runner tooling.** `scripts/ci-runner/` (7 files), `scripts/setup-ci-runner.sh`, `tests/test_ci_runner_provisioning.py`, `.github/actionlint.yaml`: 10 files, 2,916 lines, plus the eight runner entries in `AGENTS.repo-invariants.md:359-424`. No workflow edit is needed (shellcheck and ruff glob directories), and no frozen policy input is touched.
- **F-3 (dev-agent) — The rpa plugin in the image after F-1.** With the issue pipeline gone, establish whether anything in `dev-agent` still invokes the plugin. If nothing does, stop installing it (Dockerfile stages, `container/rpa-plugin.lock`, the digest and contract scripts, the plugin-immutability invariant, receipt bindings); that changes the qualified boundary, so the operator requalifies. If something does, adopt 3.0.0 instead: new ref and tree digest in `container/rpa-plugin.lock`, `RPA_PRODUCTION_REVISION` and the pinned rpa file digests in `harness_protocol/design_descriptor.py`, the `"2.4.0"` literals, a re-rendered descriptor lock, and the config pins (precedent: #157, then #160).
- **F-4 (rpa) — Bound the Stop hooks.** `plugins/rpa/hooks/run_gate.py` never reads `stop_hook_active`, so a lint or test failure that predates the session blocks every stop without limit. Small and independent.
- **F-5 (dev-agent, owner decision) — The evolution subsystem.** About 14,600 lines in `evolution/`, plus schemas, templates, and `harness_protocol/`, and 28 test files; `EVOLUTION_MODE` is `off` in production. Its frozen-policy mechanism is what makes F-1 and F-3 multi-step. Options: complete qualification and enable `observe`, park it outside the image and CI, or remove it.
- **F-6 (rpa) — Rewrite `/refactor` as a kernel skill.** `commands/refactor.md` (598 lines) mandates spawning every analyzer, validates after every phase, and stops until the user types "continue"; `docs/conventions.md` §6 and §7 already classify all three for removal.
- **F-7 (rpa) — Fold the fixed-role agent fleets into their skills.** The eight test-suite agents (read-only, so the "generator" cannot write and the "runner" does not run) and the five debt agents in legacy long form. Decide per fleet whether a thin adapter or main-context guidance serves better.
- **F-8 (rpa) — Migrate the remaining legacy commands.** `debug`, `resume_handoff`, `refactor_candidates`, `tech_debt_trends`, `create_handoff`, `commit`, and the form of `validate_plan` (mandatory spawning, a self-grading checklist), together with the session-end one-pager call sites that `scripts/validate_docs.py:93-97` currently enforces.

## Implementation Record

**Status**: complete
**Base**: `670d936` on `chore/3.0.0-dead-weight` (branched from `origin/master`; tree identical to the plan's `df75f0c`)
**Baseline**: `python3 scripts/validate_docs.py --self-test` (59 cases) and `--root .` OK; `test_run_gate.py`, `test_evidence.py`, `test_validate_session_log.py`, `test_onepager.py` all exit 0 — no pre-existing failures
**Last updated**: 2026-12-14

### Phases

| Phase | State | Invariant pass | Commit |
|---|---|---|---|
| 1: The pilot harness is gone and CI no longer runs it | complete | O-1, O-2, O-3 hold; AGENTS.md `.github/` rule satisfied (the plan lists `ci.yml`); conventions §4 — the artifact gate still binds the validator and all ten fixtures | `b2673a5` |
| 2: Dead agents, aliases, and stale names are gone | complete | O-5, O-7, O-8 hold; dev-agent's five required paths and the skills behind its `/rpa:` tokens untouched; no link left dangling (docs gate OK) | `07e3042` |
| 3: One docs gate, and the release is 3.0.0 | complete | O-3, O-4, O-6 hold; the required job keys are unchanged; final-tree run of every automated criterion in the plan passed after the last edit | `e467594` |

### Deviations

| ID | Phase | Plan says | Done instead | Reason | Obligation affected |
|---|---|---|---|---|---|
| D-1 | 2 | "The eight stale command names listed under Key Discoveries" | Also renamed `/research_codebase` to `/research-codebase` at `plugins/rpa/skills/research-codebase/references/artifact-contract.md:3` and `:98` | Same defect class, covered by O-8; the historical citation `commands/research_codebase.md … at plugin SHA a7de5f6` (`:5`) names a file at a commit and stays | None |

### Assumptions

- (Phase 3) O-6 asks the changelog to name each removal, while the Phase 2 criterion greps the whole README for the two removed agents' names and the old command names → the 3.0.0 entry identifies the two agents by role and the renamed commands by class, so both hold; the aliases are named literally, which the Phase 2 pattern (`implement_plan\.md|test_suite\.md`) does not match.

### Out-of-scope Findings

- `plugins/rpa/skills/research-codebase/evals/public/validate_artifact.py:41` still calls its gate "the repo's docs-validate CI gate"; the gate now runs inside `unit` (the fixture directory `tests/fixtures/docs-validate` keeps the name). Comment only.

### Awaiting Human Verification

None

### Blockers

None
