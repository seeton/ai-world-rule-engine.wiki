# Workflow

[日本語版](Workflow-ja)

## Default repository flow

The repository uses **issue -> repo-local worktree -> branch -> PR** as its default engineering path.

1. Start from a GitHub issue.
2. Create or reuse a repo-local worktree under `.agent-workspaces/issue-<number>/`.
3. Claim the issue/worktree pairing before editing shared code.
4. Work on an issue-mapped branch such as `feat/<issue>-slug` or `docs/<issue>-slug`.
5. Open a PR linked back to the issue.

The contributing guide explicitly avoids home-directory clones or extra checkouts outside the repository boundary.

## Guarded worktree workflow

The repository documents a guard workflow for multi-agent safety.

Typical commands are:

```bash
bash scripts/worktree.sh ensure <issue-number> <branch-name>
bash scripts/agent_guard.sh claim-issue <issue-number> .agent-workspaces/issue-<number>
bash scripts/agent_guard.sh status
```

Before pushing updates to a PR, the documented flow also claims the PR ownership for that worktree.

Exclusive operations such as these should go through `bash scripts/agent_guard.sh run-exclusive ...`:

- `git checkout`
- `git clean`
- `npm install`
- server startup commands

This convention is reinforced by [Issue #10](https://github.com/seeton/ai-world-rule-engine/issues/10), [Issue #11](https://github.com/seeton/ai-world-rule-engine/issues/11), and [Issue #27](https://github.com/seeton/ai-world-rule-engine/issues/27).

## Godot launch workflow

For Godot work, the documented flow is to launch from the issue worktree rather than from the repo root:

```bash
bash scripts/launch_godot.sh <issue-number>
```

Useful variants:

- `bash scripts/launch_godot.sh <issue-number> --dry-run`
- `bash scripts/launch_godot.sh <issue-number> -- --editor`

This keeps the launch path aligned with the claimed worktree and current issue scope.

## Documentation delivery rule

The repository's workflow docs also state that **changes which do not require user-side validation should usually continue through commit, push, and PR creation** rather than stopping at local edits.

That matters especially for:

- documentation
- non-interactive code/config updates
- other changes that do not depend on player-side verification

GitHub wiki pages are the practical exception to the PR part of that rule: they live in the wiki repository, so they are typically published by normal git commit/push in the wiki repo itself.

## Review and merge policy

When a target workflow requires Copilot automatic review, the repository docs say the PR should **not be merged until that automatic review has completed**.

If no automatic review is configured or available for that PR, normal human review and merge judgment still apply.

## Rule package contribution model

Rule package changes follow a **clone / fork / upstream** model:

1. clone an existing package when a mechanic already fits
2. fork it when a variant is needed
3. create from scratch only when no package is a good base

Preserve provenance metadata:

- `source_repo`
- `source_ref`
- `forked_from`
- `suggested_pr_target`

See [Rule Packages](Rule-Packages) for the package-side details.

## Versioning policy

The documented gameplay/runtime line starts at **`0.1.0-alpha.1`**.

- Use **minor** bumps for larger gameplay/runtime feature steps.
- Use the **alpha suffix** for the next iteration of the same target release.
- Use **patch** bumps for fixes and maintenance releases.
- Treat PoC4 Codex connectivity as a **parallel PoC**, not the main signal for incrementing the alpha line.

## Validation status

The repository documents package structure and review expectations, but the contributor-facing validation command flow is still a roadmap item rather than a finalized wiki contract. Track that work in [Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7).
