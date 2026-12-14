---
date: 2026-12-14
repository: rpa
git_commit: d95cce4
branch: chore/plaintalk-dev-agent-policy-v2
status: approved
---

# Move rpa to the reusable Codex review gate Implementation Plan

## Overview

Replace rpa's 141-line inline `codex-review-window` workflow with the thin stub that every other fleet repository uses, which calls `dsmolchanov/codex-review-gate` at `eeb2c1e`. Add the gate's companion `codex-verdict-waker` workflow.

This reverses one exclusion in [the 3.0.0 plan](2026-12-14-unhobbling-dead-weight-removal.md), which recorded that the owner had declined this migration. The owner declined because of the review token. Later the same day:

- the owner put one `CODEX_REQUEST_TOKEN` into every repository they work in, rpa included;
- the owner asked for review on all of them;
- the owner approved this migration explicitly.

## Desired End State

Pull requests in rpa are gated exactly like the rest of the fleet:

- **Fail-closed.** A missing verdict fails.
- **Clean verdicts in comments.** A clean Codex verdict that arrives as a comment counts.
- **Re-review on push.** A new push gets a re-review request from a Codex-connected identity.
- **Round budget.** After three completed rounds, only P0 blocks.

Before this change the inline gate passed advisorily whenever Codex had no formal review in the recent past. That is the usual case here, because clean verdicts arrive as comments.

## Obligations

- **O-1** — Both workflow files are byte-identical to dev-agent's `scripts/repo-templates/.github/workflows/` at dev-agent `d0eec5f`. That pins `dsmolchanov/codex-review-gate` at `eeb2c1e`. Verified by the Phase 1 hash criterion.
- **O-2** — Branch protection on `master` requires `codex-review-window / codex-review-window` in place of the bare `codex-review-window`, and still requires `lint`, `unit`, `integration`, `e2e`, `coverage`. Verified by the Phase 1 protection criterion.
- **O-3** — The repository holds the `CODEX_REQUEST_TOKEN` secret the stub forwards. Verified by the Phase 1 secret criterion.
- **O-4** — Nothing else changes: the PR touches only the two workflow files and this plan. Verified by the Phase 1 file-list criterion.

## What We're NOT Doing

- **No policy refresh.** Root `AGENTS.md` and `CLAUDE.md` stay on the v1 policy; the owner asked for review coverage, not a policy refresh.
- **No `ci.yml` change.**
- **No change to `codex-review-gate` itself.**

## Decisions and Assumptions

- **A-1** (decided by user, 2026-12-14) — Move rpa to the reusable gate as part of "review on every repository I work in". This supersedes the exclusion in the 3.0.0 plan, whose reason, the token, no longer holds.
- **A-2** (derived from repository) — The stubs come from dev-agent's bootstrap (`scripts/bootstrap-dsmolchanov-repo.sh dsmolchanov/rpa --gate-only`) rather than being hand-written. The protection flip comes from the same script with `--protection-only`, run before this PR merges. That is the cutover order the script prescribes for a repository protected with the bare context.

## Current State Analysis

- **Inline gate.** `.github/workflows/codex-review-window.yml` on `master` (`d95cce4`) is the 2026-08-30 copy. It polls for a formal review on the head commit for 780 s. Without one, it passes advisorily unless the repository shows a Codex formal review within seven days. rpa#27 merged through exactly that path.
- **Protection** was flipped on 2026-12-14 by `--protection-only`. It now reads `lint`, `unit`, `integration`, `e2e`, `coverage`, `codex-review-window / codex-review-window`; `strict` stays true and admins are not enforced.

## Implementation Approach

Bootstrap-generated stubs plus the prescribed protection order; this plan only records the authorization and the checks.

## Phase 1: rpa runs the fleet gate

### Overview

The stub and the waker replace the inline gate in one pull request, and protection already names the stub's check.

### Changes Required

- `.github/workflows/codex-review-window.yml` — the inline gate becomes the stub that calls `codex-review-gate@eeb2c1e`.
- `.github/workflows/codex-verdict-waker.yml` (new) — the waker stub at the same pin.
- Branch protection on `master` (repository setting, not a file) — the required gate context becomes the two-part name.

### Success Criteria

#### Automated Verification

- [x] `shasum -a 256 .github/workflows/codex-review-window.yml .github/workflows/codex-verdict-waker.yml` prints `160bfadac1aaacefb6f348cfc83a5dc2f767b92fafd47af0bacaddb070a52b11` and `4cba10dde3cb930b0b5f7286052057b99ef75637057da1b9f3e897c82f2b3e2e` (O-1)
- [x] `gh api repos/dsmolchanov/rpa/branches/master/protection --jq '.required_status_checks.contexts'` lists `codex-review-window / codex-review-window`, `lint`, `unit`, `integration`, `e2e`, `coverage` and not the bare `codex-review-window` (O-2)
- [x] `gh api repos/dsmolchanov/rpa/actions/secrets/CODEX_REQUEST_TOKEN --jq .name` prints `CODEX_REQUEST_TOKEN` (O-3)
- [x] `git diff --name-only origin/master...HEAD` lists exactly the two workflow files and this plan (O-4)
- [x] `python3 scripts/validate_docs.py --root .` prints `docs validation OK` (O-4)

---

## Testing Strategy

The gate tests itself on this pull request: the stub's own run must report `codex-review-window / codex-review-window` and reach a verdict. The gate's executable tests live in `codex-review-gate`.

## Performance Considerations

Not applicable. The stub's wait is bounded by the reusable workflow.

## Migration and Rollback

Revert the squash commit and run `--protection-only` in reverse: put the bare `codex-review-window` context back in place of the two-part name.

## References

- [2026-12-14-unhobbling-dead-weight-removal.md](2026-12-14-unhobbling-dead-weight-removal.md) — the exclusion this plan supersedes.
- `dsmolchanov/codex-review-gate` README — stub usage, the waker, and the required-context name.
- dev-agent `scripts/bootstrap-dsmolchanov-repo.sh` — the `--gate-only` and `--protection-only` modes.
