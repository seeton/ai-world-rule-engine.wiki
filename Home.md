# AI World Rule Engine Wiki

**English and Japanese pages are maintained in parallel where practical.**
[日本語版はこちら](Home-ja)

## What is this project?

This project is building a **Godot 4 world simulation sandbox**.

The player asks for a mechanic or change they want in the world, the system proposes or installs rule packages, and the simulation applies those rules to characters, objects, and the wider world state.

In plain terms:

- you describe what should happen
- the game/runtime turns that into rules
- the world updates over time
- you inspect the result and keep iterating

The current state is still a **prototype line**, not a finished commercial game. The repository already contains a playable scene flow, a GM-driven inspection path, and a rule-package workflow, but many broader product features are still tracked in open issues.

## Current experience at a glance

`ai-world-rule-engine` now centers on the active Godot project under [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world).

Today the repository shows three important layers:

1. **Playable world flow**: `scenes/Main.tscn` starts from the Godot-side playable experience.
2. **GM / inspector flow**: the project still exposes rule, entity, and world inspection through the current UI shell.
3. **Data-driven rule workflow**: mechanics are carried as declarative JSON rule packages rather than arbitrary scripts.

The older repo-root Node app remains legacy material and is **not** the primary runtime documented here.

## Start here

- [Architecture](Architecture)
- [Workflow](Workflow)
- [PoC Tracks](PoC-Tracks)
- [Rule Packages](Rule-Packages)
- [Rule Model](Rule-Model)
- [Roadmap](Roadmap)

## Current repository map

- `godot-world/project.godot` - Godot project entry point
- `godot-world/scenes/Main.tscn` - active main scene
- `godot-world/scripts/core/` - `WorldState`, runtime, and template logic
- `godot-world/scripts/ui/` - current GM / desktop inspector UI
- `godot-world/scripts/game/` - world-scene gameplay scripts
- `godot-world/rules/schema/` - rule package schema
- `godot-world/rules/packages/` - built-in rule packages
- `godot-world/docs/` - deeper repository-side docs

## Versioning policy

The documented gameplay/runtime track starts at **`0.1.0-alpha.1`**.

- The alpha track is for real gameplay/runtime work such as rule hierarchy, overlays, lifecycle controls, and world-order style mechanics.
- PoC4 Codex connectivity is treated as a **parallel PoC**, not the main signal for incrementing the alpha line.
- Before `1.0.0`, the working convention is:
  - bump **minor** for a larger gameplay/runtime feature step
  - bump the **alpha suffix** for the next iteration of the same target release
  - bump **patch** for fixes and maintenance-focused releases

## What this wiki covers

This wiki is built from:

- facts already visible in the repository
- workflow rules documented in repository docs
- planned work tracked in open GitHub issues

Use [Architecture](Architecture), [Rule Packages](Rule-Packages), and [Rule Model](Rule-Model) for the **current shape** of the project. Use [PoC Tracks](PoC-Tracks) for what each PoC has already delivered and what is still active. Use [Roadmap](Roadmap) for the **planned backlog**.
