# アーキテクチャ

[English version](Architecture)

## 実行系の基盤

アクティブな実行系は [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world) 配下の Godot プロジェクトです。

- `project.godot` でメインシーンとして `res://scenes/Main.tscn` を指定しています。
- `WorldState` は `res://scripts/core/WorldState.gd` から autoload されます。
- `SimulationRuntime.gd` が可変な world dictionary と fixed-step シミュレーションループを保持します。
- `RuleTemplates.gd` は現在のデスクトップ PoC 向けにインストール可能なテンプレートルールを提供します。

`WorldState` が公開している主な API は次の通りです。

- `submit_player_task(task_text)`
- `clone_rule(rule_id)`
- `create_rule_from_patch(rule_patch)`
- `get_world_snapshot()`
- `get_available_rule_templates()`
- `advance_tick(delta_seconds)`

## UI シェル

`godot-world/scenes/Main.tscn` には `scripts/ui/main_desktop.gd` が接続されています。

現状の UI シェルは次を主対象にしています。

- プレイヤータスクの送信
- ルールテンプレートのインストール
- インストール済みルールの複製
- world snapshot の確認
- シミュレーション tick の手動進行

これはフル機能のゲーム内オーサリング環境ではなく、まずはデスクトップシェル / PoC として設計されています。

## ルールパッケージシステム

ルールパッケージは `godot-world/rules/packages/` にあり、Godot 側 integration 層の構造チェックによって読み込まれます。

現在の組み込み例:

- `hunger.rule.json`
- `sleep.rule.json`
- `health.rule.json`
- `mana_absorption.rule.json`

パッケージモデルの中心は以下です。

- `godot-world/rules/schema/rule_package.schema.json`
- `godot-world/docs/rule_packages.md`
- `scripts/integration/rule_package_repository.gd`

重要な設計方針は、パッケージを **宣言的** に保つことです。`source_repo`、`source_ref`、`forked_from`、`suggested_pr_target` といったメタデータは持ちますが、任意コードは実行しません。

## 現在の境界

repo の構造自体はすでに整理されていますが、いくつかの機能はまだ完成済み機能ではなく roadmap 上の課題です。

- repo 全体の validation フロー整備は継続中です（[Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7)）
- save/load 対応は別 issue で追跡中です（[Issue #8](https://github.com/seeton/ai-world-rule-engine/issues/8)）
- custom rule patch の review/install UX 強化も別 issue で追跡中です（[Issue #9](https://github.com/seeton/ai-world-rule-engine/issues/9)）

issue 単位の計画は [Roadmap-ja](Roadmap-ja) を参照してください。
