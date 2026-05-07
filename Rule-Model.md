# Rule Model

[日本語版](Rule-Model-ja)

## Why rules are modeled hierarchically

The project does not treat every rule as an isolated flat toggle.

Instead, the documented model assumes that some rules provide the foundation or capability that other rules depend on. This is why the repository talks about **parent rules**, **child rules**, and rule-tree views.

## Parent and child rule invariants

The current documented invariants are:

- rules can have parent rules and child rules
- a child rule can only apply after all required parent rules are already applied
- a child rule may depend on multiple parent rules

This makes the rule system closer to a capability graph than a purely independent list of effects.

## How the current repo exposes hierarchy

The current UI/runtime flow already expects hierarchy-related metadata in snapshots and rule data.

Important fields include:

- `resolved_parent_rule_ids`
- `parent_rule_ids`
- `requires_rule_kinds`
- `provides_rule_kinds`

The current desktop/GM inspector can:

- build a tree from resolved parent ids when those links exist
- fall back to required/provided kinds when direct parent links are not resolved yet
- continue to show a flat list/detail view when older or thinner snapshots do not provide the richer hierarchy fields

## Representation

The project also documents a rule-display concept called **Representation**.

The important invariant is that a rule's representation should still exist internally even when the rule does not render an obvious visible object in the world.

That matters because:

- some rules have a visible in-world effect or proxy
- some rules, such as gravity-style rules, may change behavior without a dedicated visible mesh/sprite
- the system still needs a stable way to reason about that rule in trees, inspectors, and future overlays

So the project documentation treats "no visible object" and "no internal representation" as different things.

## Concrete examples in the current direction

The existing issue set gives representative examples of the intended hierarchy:

- object-style rules can provide capabilities that ownership-style rules require
- broader `world-order` rules are planned as a parent/child hierarchy rather than unrelated one-off patches
- in-game rule tree overlays are planned to expose the same relationships during gameplay, not only in inspector UI

See:

- [Issue #45](https://github.com/seeton/ai-world-rule-engine/issues/45)
- [Issue #48](https://github.com/seeton/ai-world-rule-engine/issues/48)
- [Issue #49](https://github.com/seeton/ai-world-rule-engine/issues/49)
- [Issue #61](https://github.com/seeton/ai-world-rule-engine/issues/61)
- [Issue #62](https://github.com/seeton/ai-world-rule-engine/issues/62)

## Relationship to packages and runtime

- [Rule Packages](Rule-Packages) describes how hierarchy metadata travels in declarative package data.
- [Architecture](Architecture) describes how snapshot-driven UI and scene layers consume those rule relationships.
- [Roadmap](Roadmap) shows the open work still extending this model.
