# Architecture

[日本語版](Architecture-ja)

## Runtime foundation

The active runtime is the Godot project under [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world).

- `project.godot` sets `res://scenes/Main.tscn` as the main scene.
- `WorldState` is autoloaded from `res://scripts/core/WorldState.gd`.
- `SimulationRuntime.gd` owns the mutable world snapshot and fixed-step simulation loop.
- `RuleTemplates.gd` provides installable template rules.

`WorldState` is the current high-level bridge between UI/gameplay flows and the simulation runtime. Its exposed entry points include:

- `submit_player_task(task_text)`
- `clone_rule(rule_id)`
- `create_rule_from_patch(rule_patch)`
- `get_world_snapshot()`
- `get_available_rule_templates()`
- `advance_tick(delta_seconds)`
- `set_entity_position(entity_id, position_patch)`

## Playable scene and GM flow

The project is no longer only a static inspector shell.

The current repository also documents a **scene-first playable flow**:

1. start from `scenes/Main.tscn`
2. move through the world
3. approach the GM and interact
4. inspect or extend rules through the existing GM-driven UI flow

The older inspector-heavy UI still matters, but it now sits as a supporting layer rather than the only way to experience the project.

## UI layers

Two UI-oriented layers are visible in the repository today.

### 1. World scene layer

Gameplay-side scripts under `godot-world/scripts/game/` read the world snapshot and render the current world state in-scene.

The 3D scene path consumes `snapshot["three_d_preview"]`, including payloads such as:

- `renderables`
- `lighting`
- `gravity`
- `camera`

This allows the runtime to expose a deterministic preview contract rather than scene-specific arbitrary logic.

### 2. GM / desktop inspector layer

The current UI shell under `godot-world/scripts/ui/main_desktop.gd` still handles:

- submitting player tasks
- listing/installing templates
- cloning installed rules
- inspecting entities and world state
- browsing rule relationships

That inspector now derives richer presentation directly from the snapshot instead of requiring a completely separate backend view model.

## Rule data and hierarchy

The repository centers on **declarative rule packages**, not embedded gameplay scripts.

Current built-in package examples include:

- `hunger.rule.json`
- `sleep.rule.json`
- `health.rule.json`
- `mana_absorption.rule.json`

The package model is defined by:

- `godot-world/rules/schema/rule_package.schema.json`
- `godot-world/docs/rule_packages.md`
- `godot-world/scripts/integration/runtime_rule_patch_compiler.gd`

The UI and runtime already expect rule hierarchy metadata in snapshot data. Current fields and conventions include:

- resolved parent links such as `resolved_parent_rule_ids`
- fallback parent id fields such as `parent_rule_ids`
- requirement metadata such as `requires_rule_kinds`
- provider metadata such as `provides_rule_kinds`

See [Rule Packages](Rule-Packages) for the package shape and [Rule Model](Rule-Model) for the hierarchy/representation rules.

## World snapshot as the shared contract

The current architecture leans on `get_world_snapshot()` as the shared contract across runtime, UI, and scene rendering.

Important snapshot areas already used in the repo include:

- `entities`
- `installed_rules`
- `event_log`
- `three_d_preview`

This keeps the current project closer to a **data-first simulation architecture** than a collection of tightly coupled scene-only scripts.

## Present boundaries

The architecture is coherent, but several capabilities are still tracked as roadmap work rather than finished platform guarantees:

- repository-wide validation flow is still being formalized ([Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7))
- save/load support is tracked separately ([Issue #8](https://github.com/seeton/ai-world-rule-engine/issues/8))
- richer custom rule review/install UX is tracked separately ([Issue #9](https://github.com/seeton/ai-world-rule-engine/issues/9))
- broader rule hierarchy/representation documentation is being expanded ([Issue #49](https://github.com/seeton/ai-world-rule-engine/issues/49))
- in-game rule tree overlay and broader world-order hierarchy are tracked separately ([Issue #61](https://github.com/seeton/ai-world-rule-engine/issues/61), [Issue #62](https://github.com/seeton/ai-world-rule-engine/issues/62))

Use [Roadmap](Roadmap) for the planned backlog.
