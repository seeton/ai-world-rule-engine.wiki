# PoC Tracks

[日本語版](PoC-Tracks-ja)

## How to read this page

This page summarizes **what each prototype track has already established** and **what is still actively being pushed**.

- **Already done** means the work is visible either in the current repository state or in closed issues that established that PoC step.
- **Currently active** means the work is still tracked by open issues and should be treated as ongoing rather than finished.

## At a glance

| Track | Role today | Already done | Currently active |
| --- | --- | --- | --- |
| Early desktop vertical slice | Historical foundation before the current named PoC split | one player + one GM, Japanese-first GM flow, walkable 2D scene, clock HUD, clearer interaction affordances | no longer the main named PoC, but it remains the base that later PoCs build on |
| PoC2 | Main 2D demonstration line | Japanese-first 2D world flow and GM-driven inspection path are already present in the repo | finish object / ownership rule proof and parent-child rule tree proof in the main 2D path |
| PoC3 | Separate 3D proof path | GM-triggered `3D化`, same-world 2D -> 3D switch, `three_d_preview` snapshot contract, light/gravity proof hooks | keep the 3D path available as a partial proof without replacing PoC2 as the mainline |
| PoC4 | Future-facing Codex + GitHub issue bridge | main PoC scope and safety/policy decomposition are defined in issues | end-to-end in-game rule proposal generation and consent-gated GitHub issue creation are still in progress |

## Early desktop vertical slice

This was the earlier parent PoC line around [Issue #30](https://github.com/seeton/ai-world-rule-engine/issues/30). It predates the current PoC2 / PoC3 / PoC4 split and established the playable/inspectable Godot slice that the current work still builds on.

### Already done

Closed child issues under that slice established the following:

- [#36](https://github.com/seeton/ai-world-rule-engine/issues/36): seed exactly one player and one game master in the runtime-facing world state
- [#37](https://github.com/seeton/ai-world-rule-engine/issues/37): create the player-facing shell with GM chat and a clock HUD that appears after the time rule is active
- [#38](https://github.com/seeton/ai-world-rule-engine/issues/38): replace the old card-style screen with a plain walkable 2D scene
- [#39](https://github.com/seeton/ai-world-rule-engine/issues/39): make the GM screen Japanese-first and support returning to the world
- [#40](https://github.com/seeton/ai-world-rule-engine/issues/40): polish the 2D layout, hints, and stable clock placement
- [#41](https://github.com/seeton/ai-world-rule-engine/issues/41): improve in-world GM affordances and interaction clarity

### Current role

This is no longer the main named PoC label, but it still matters because PoC2 and PoC3 both inherit:

- the one-player / one-GM world setup
- the Japanese-first GM interaction pattern
- the playable 2D starting world
- the "enter the GM flow, then return to the world" rhythm

## PoC2

PoC2 is the **main 2D demonstration line**.

Its job is to make the default player-facing path good for proving rule relationships in a Japanese-first playable flow.

### Already done

Visible repository work already supports part of that path:

- the player starts in a playable 2D world
- the GM interaction path exists and is Japanese-first
- the current inspector/GM UI can derive richer rule presentation from snapshot data
- the current UI already understands hierarchy-related fields such as `resolved_parent_rule_ids`, `requires_rule_kinds`, and `provides_rule_kinds`
- the world panel already exposes entity/object relationships such as ownership, containment, and location fields

### Currently active

Open issues still pushing PoC2 are:

- [#45](https://github.com/seeton/ai-world-rule-engine/issues/45): prove object rules, ownership rules, and parent-child capability resolution in Japanese player-facing UI
- [#48](https://github.com/seeton/ai-world-rule-engine/issues/48): keep PoC2 as the default 2D mainline and complete the object/ownership demonstration there

In practice, PoC2 is where the project is trying to show:

- object rules providing required parent capability
- ownership rules depending on that capability
- a readable rule tree and object/ownership state in the main 2D flow

## PoC3

PoC3 is the **separate 3D proof path**.

It is not meant to replace the main PoC2 line. Instead, it proves that the same world can cross into a 3D presentation path while staying tied to the same runtime/snapshot model.

### Already done

Closed issue [#47](https://github.com/seeton/ai-world-rule-engine/issues/47) and the current repo state already show:

- the game starts in a 2D world
- the player can move in that 2D world
- the GM can apply `3D化`
- the world can switch to a 3D path without rebooting into a different product

The current repo also exposes the main supporting pieces:

- `snapshot["three_d_preview"]` as the shared 3D payload contract
- renderables, lighting, gravity, and camera hints in that payload
- light/gravity rule hooks that demonstrate visible changes after the 3D switch
- GM-facing UI text and runtime data that explicitly frame this as PoC3-style world management

### Currently active

PoC3 is still active mainly as a **preserved partial proof** inside [#48](https://github.com/seeton/ai-world-rule-engine/issues/48).

That means:

- keep the 3D path available
- keep it useful for proving `3D化`, lighting, and gravity behavior
- do **not** promote it over PoC2 as the default mainline

## PoC4

PoC4 is the **Codex-to-rule-proposal-to-GitHub-issue bridge**.

This is the most future-facing PoC track: it tries to prove that a player can ask for a new rule in-game, review a structured proposal, and only then create a GitHub issue with explicit consent.

### Already done

The repository and issue set already establish important groundwork:

- [#60](https://github.com/seeton/ai-world-rule-engine/issues/60) defines the end-to-end PoC goal and the consent-first issue-creation requirement
- [#64](https://github.com/seeton/ai-world-rule-engine/issues/64) carved out the safety model around dry-run defaults and sandbox-vs-production issue targets
- [#65](https://github.com/seeton/ai-world-rule-engine/issues/65) carved out the controller-separation direction so PoC4 UI logic does not simply bloat `main_desktop.gd`
- the existing rule-package/compiler flow already provides a schema-safe direction for structured proposals instead of arbitrary script generation

### Currently active

PoC4 remains in progress through:

- [#60](https://github.com/seeton/ai-world-rule-engine/issues/60): the main end-to-end flow itself
- [#63](https://github.com/seeton/ai-world-rule-engine/issues/63): login assumptions and local-only credential policy for future multi-provider expansion

What is still actively being pursued:

- actual in-game Codex-backed rule proposal generation
- review UI that shows the proposal before any external action
- explicit player consent gating
- GitHub issue creation only after that consent
- a workflow that records enough structured data to hand off into issue -> branch -> PR

## Relationship between the PoCs

The PoCs are related, but they are **not the same kind of track**:

- the early desktop slice established the playable/inspectable base
- PoC2 is the current main 2D gameplay/rule-proof line
- PoC3 is the separate 3D proof path
- PoC4 is the future-facing external integration proof

That is why the wiki and issue set keep distinguishing the gameplay/runtime alpha line from PoC4.
