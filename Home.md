# AI World Rule Engine Wiki

**English is the canonical wiki language.** Japanese companion pages are maintained where practical.  
[日本語版はこちら](Home-ja)

## Project at a glance

`ai-world-rule-engine` is a Godot 4 world simulation project centered on **data-driven rule packages** and a **deterministic desktop runtime**.

- Active product: [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world)
- Repository overview: [`README.md`](https://github.com/seeton/ai-world-rule-engine/blob/main/README.md)
- Contribution workflow: [`CONTRIBUTING.md`](https://github.com/seeton/ai-world-rule-engine/blob/main/CONTRIBUTING.md)
- Rule package format: [`godot-world/docs/rule_packages.md`](https://github.com/seeton/ai-world-rule-engine/blob/main/godot-world/docs/rule_packages.md)

The older repo-root Node app remains as legacy material and is **not** the main runtime documented here.

## Core themes

1. **Godot 4 desktop runtime** with `WorldState` as an autoload singleton.
2. **Safe declarative rule packages** stored as JSON, not embedded scripts.
3. **Issue-driven development** using repo-local worktrees under `.agent-workspaces/`.

## Start here

- [Architecture](Architecture)
- [Workflow](Workflow)
- [Roadmap](Roadmap)

## Current repository map

- `godot-world/project.godot` - Godot project entry point
- `godot-world/scenes/Main.tscn` - desktop shell scene
- `godot-world/scripts/core/` - world state and simulation runtime
- `godot-world/scripts/ui/` - desktop UI shell
- `godot-world/rules/schema/` - rule package schema
- `godot-world/rules/packages/` - built-in rule packages

## What the wiki covers

This wiki is built from current repository docs and open GitHub issues. It aims to separate:

- **current facts** already visible in the repo
- **planned work** tracked in open issues

Use [Roadmap](Roadmap) for the planned backlog and [Architecture](Architecture) for the present structure.
