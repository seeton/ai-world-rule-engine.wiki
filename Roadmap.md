# Roadmap

[日本語版](Roadmap-ja)

This page is a curated summary of the current open issues shaping the repository backlog. Use the issue bodies as the source of truth for exact scope and acceptance criteria.

For a narrative view of what each PoC has already delivered and what is still active, see [PoC Tracks](PoC-Tracks).

## Documentation and workflow

| Issue | Focus | Planned result |
| --- | --- | --- |
| [#11](https://github.com/seeton/ai-world-rule-engine/issues/11) | Repo-local workspace docs and cleanup | Keep the repository-local workspace convention documented and clean. |
| [#14](https://github.com/seeton/ai-world-rule-engine/issues/14) | Copilot skill / custom agent support | Add repository-specific issue and PR resolution automation. |
| [#52](https://github.com/seeton/ai-world-rule-engine/issues/52) | Auto-PR rule for non-validated changes | Make docs/config workflow continue through commit, push, and PR when user validation is not needed. |
| [#54](https://github.com/seeton/ai-world-rule-engine/issues/54) | Copilot auto review merge policy | Clarify that PRs requiring automatic review should not merge before that review completes. |
| [#66](https://github.com/seeton/ai-world-rule-engine/issues/66) | Alpha versioning policy | Document the gameplay/runtime alpha track separately from the PoC4 line. |

## Core runtime and rule system

| Issue | Focus | Planned result |
| --- | --- | --- |
| [#1](https://github.com/seeton/ai-world-rule-engine/issues/1) | Foundation integration | Keep Main scene, autoload, runtime, UI shell, and rule library aligned. |
| [#2](https://github.com/seeton/ai-world-rule-engine/issues/2) | Bootstrap validation and docs | Verify file-level consistency and document current limitations. |
| [#7](https://github.com/seeton/ai-world-rule-engine/issues/7) | Validation tooling | Add repeatable repository-level checks for rule packages and file consistency. |
| [#8](https://github.com/seeton/ai-world-rule-engine/issues/8) | World snapshots | Add save/load support for persistent world state. |
| [#9](https://github.com/seeton/ai-world-rule-engine/issues/9) | Rule review UI | Let players inspect and approve AI-proposed rule patches before install. |
| [#49](https://github.com/seeton/ai-world-rule-engine/issues/49) | Rule hierarchy and representation invariants | Make parent/child rule rules and representation expectations explicit in project docs. |

## Current gameplay / PoC slices

| Issue | Focus | Planned result |
| --- | --- | --- |
| [#45](https://github.com/seeton/ai-world-rule-engine/issues/45) | Object / ownership rule PoC | Prove object rules, ownership rules, and parent-child rule trees in Japanese player-facing UI. |
| [#48](https://github.com/seeton/ai-world-rule-engine/issues/48) | PoC2 mainline + separate 3D proof | Keep the 2D PoC2 flow as the main path while preserving 3D as a separate proof path. |
| [#60](https://github.com/seeton/ai-world-rule-engine/issues/60) | In-game Codex proposal -> GitHub issue PoC | Generate new rule proposals in-game and only create GitHub issues after explicit player consent. |
| [#61](https://github.com/seeton/ai-world-rule-engine/issues/61) | In-game rule tree overlay | Add a T-key overlay that shows the rule tree in both 2D and 3D worlds. |
| [#62](https://github.com/seeton/ai-world-rule-engine/issues/62) | `world-order` hierarchy | Add a peaceful world-order rule package hierarchy that fits the current runtime and snapshot flow. |
| [#63](https://github.com/seeton/ai-world-rule-engine/issues/63) | PoC4 login / credential policy | Keep `gh auth login` / `codex login` as the PoC assumption and define local-only credential handling for future API integrations. |

## How to read this roadmap

- Treat wiki architecture pages as **current-state references**.
- Treat this roadmap as the **planned-state index**.
- When a wiki page and an issue body diverge, prefer the issue body for planned behavior.
