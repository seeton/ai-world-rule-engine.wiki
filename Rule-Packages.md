# Rule Packages

[日本語版](Rule-Packages-ja)

## What a rule package is

A rule package is the repository's portable, reviewable unit for world mechanics.

Instead of embedding arbitrary scripts in content files, the project carries mechanics as **structured JSON packages** with provenance metadata and a declarative `patch` payload.

## Where packages live

- `godot-world/rules/schema/` - schema contract
- `godot-world/rules/packages/` - built-in packages
- `godot-world/scripts/integration/` - repository/compiler bridge code
- `godot-world/docs/rule_packages.md` - deeper package workflow notes

Current built-in examples include:

- `hunger.rule.json`
- `sleep.rule.json`
- `health.rule.json`
- `mana_absorption.rule.json`

## Required package shape

The package model is centered on fields such as:

- `package_id`
- `display_name`
- `description`
- `version`
- `author`
- `source_repo`
- `source_ref`
- `forked_from`
- `suggested_pr_target`
- `tags`
- `match_phrases`
- `community`
- `patch`

The top-level `patch` object is important: it is the payload the runtime-side compiler and repository helpers expect to consume.

## Safety model

Packages stay **declarative**.

- no embedded GDScript
- no arbitrary code execution
- structured operations only
- human review still expected for custom drafts

Documented operation families include:

- `upsert_stat`
- `upsert_rule`
- `add_event_binding`
- `add_relation`

The package metadata can also carry higher-level relationship hints such as:

- `requires_rule_kinds`
- `provides_rule_kinds`
- `install_actions`

Some richer operations are preserved as `deferred_operations` for future core/runtime support instead of being executed as arbitrary logic today.

## Player and contributor workflow

The current documented workflow is:

1. **Clone** an existing package when the mechanic already fits.
2. **Fork** it when a variant is needed.
3. **Create from scratch** only when no existing package is a good base.

The system can:

- score built-in packages by tags and match phrases
- return a `clone_candidate` when an existing package fits
- return a `draft_custom_rule_patch` when a new mechanic or variant is needed

That draft keeps the same safe package shape and can carry provenance fields for future upstream contribution.

## Provenance and community metadata

Packages are meant to stay traceable across local changes and future upstream sharing.

Important metadata includes:

- `source_repo`
- `source_ref`
- `forked_from`
- `suggested_pr_target`
- community reactions such as `likes`, `dislikes`, and `alternative_package_ids`

This lets the project model local variants now while preserving room for later GitHub-style sync and upstream PR flows.

## Runtime bridge

`res://scripts/integration/runtime_rule_patch_compiler.gd` currently compiles safe package data into the runtime's simpler `rule_patch` shape.

Today that bridge already covers:

- baseline stat effects from `upsert_stat`
- `tick_delta` style rule updates through `upsert_rule`
- pass-through hierarchy/install metadata such as `requires_rule_kinds`, `provides_rule_kinds`, and `install_actions`

Other richer operation types remain in `deferred_operations` until the runtime grows direct support for them.

## Relationship to the rest of the wiki

- See [Rule Model](Rule-Model) for parent/child rule relationships and representation rules.
- See [Architecture](Architecture) for how packages plug into the shared world snapshot flow.
- See [Roadmap](Roadmap) for package-related planned work such as richer hierarchy, overlays, and approval UX.
