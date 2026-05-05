# Architecture

[日本語版](Architecture-ja)

## Runtime foundation

The active runtime is the Godot project under [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world).

- `project.godot` sets `res://scenes/Main.tscn` as the main scene.
- `WorldState` is autoloaded from `res://scripts/core/WorldState.gd`.
- `SimulationRuntime.gd` owns the mutable world dictionary and fixed-step simulation loop.
- `RuleTemplates.gd` provides installable template rules for the current desktop proof of concept.

`WorldState` currently exposes a small API surface:

- `submit_player_task(task_text)`
- `clone_rule(rule_id)`
- `create_rule_from_patch(rule_patch)`
- `get_world_snapshot()`
- `get_available_rule_templates()`
- `advance_tick(delta_seconds)`

## UI shell

`godot-world/scenes/Main.tscn` attaches `scripts/ui/main_desktop.gd`.

The current shell focuses on:

- submitting player tasks
- installing rule templates
- cloning installed rules
- inspecting world snapshots
- manually advancing simulation ticks

This is intentionally a desktop shell / PoC layer, not yet a full in-game authoring workflow.

## Rule package system

Rule packages live under `godot-world/rules/packages/` and are validated by repository-side structure checks inside the Godot integration layer.

Current built-in examples:

- `hunger.rule.json`
- `sleep.rule.json`
- `health.rule.json`
- `mana_absorption.rule.json`

The package model is defined by:

- `godot-world/rules/schema/rule_package.schema.json`
- `godot-world/docs/rule_packages.md`
- `scripts/integration/rule_package_repository.gd`

Important design choice: packages stay **declarative**. They carry metadata such as `source_repo`, `source_ref`, `forked_from`, and `suggested_pr_target`, but they do not execute arbitrary code.

## Present boundaries

The repository already shows a coherent structure, but several capabilities are still tracked as roadmap work rather than finished platform features:

- repository-wide validation flow is still being formalized ([Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7))
- save/load support is tracked separately ([Issue #8](https://github.com/seeton/ai-world-rule-engine/issues/8))
- richer review/install UX for custom rule patches is tracked separately ([Issue #9](https://github.com/seeton/ai-world-rule-engine/issues/9))

Use [Roadmap](Roadmap) for the issue-level plan.
