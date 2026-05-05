# Workflow

[日本語版](Workflow-ja)

## Default development flow

The repository uses **issue -> repo-local worktree -> branch -> PR** as its default path.

1. Start from a GitHub issue.
2. Create or reuse a repo-local worktree under `.agent-workspaces/<issue-or-scope>/`.
3. Use an issue-mapped branch such as `feat/<issue>-slug` or `docs/<issue>-slug`.
4. Open a PR linked back to the issue.

The contributing guide explicitly avoids home-directory clones or extra checkouts outside the repository boundary.

## Multi-agent coordination

The repo workflow assumes parallel work can happen safely when each agent owns:

- one issue
- one worktree
- one branch
- one PR

Coordinator work should stay separate from implementation slices. If two changes would overlap heavily, sequence them instead of sharing the same branch.

## Repo-local workspace conventions

The documented convention is:

- preferred location: `.agent-workspaces/<issue-or-scope>/`
- keep scratch artifacts inside repo-local ignored paths
- do not create extra clones under `/Users/seeton`, `~`, or similar home locations

This convention is reinforced by the repository's agent guard workflow and is tracked further in [Issue #10](https://github.com/seeton/ai-world-rule-engine/issues/10) and [Issue #11](https://github.com/seeton/ai-world-rule-engine/issues/11).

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

## Validation status

The repository documents package structure and review expectations, but the contributor-facing validation command flow is still a roadmap item rather than a finalized wiki contract. Track that work in [Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7).
