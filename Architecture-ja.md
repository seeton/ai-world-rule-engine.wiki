# アーキテクチャ

[English version](Architecture)

## 実行系の基盤

アクティブな実行系は [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world) 配下の Godot プロジェクトです。

- `project.godot` でメインシーンとして `res://scenes/Main.tscn` を指定しています。
- `WorldState` は `res://scripts/core/WorldState.gd` から autoload されます。
- `SimulationRuntime.gd` が可変な world snapshot と fixed-step シミュレーションループを保持します。
- `RuleTemplates.gd` がインストール可能なテンプレートルールを提供します。

`WorldState` は、UI / gameplay と runtime をつなぐ現在の高位 API です。公開されている主な入口は次の通りです。

- `submit_player_task(task_text)`
- `clone_rule(rule_id)`
- `create_rule_from_patch(rule_patch)`
- `get_world_snapshot()`
- `get_available_rule_templates()`
- `advance_tick(delta_seconds)`
- `set_entity_position(entity_id, position_patch)`

## Playable scene と GM 導線

この repo は、もはや静的な inspector shell だけではありません。

現在の repo からは、**scene-first の playable flow** も確認できます。

1. `scenes/Main.tscn` から開始する
2. ワールド内を移動する
3. GM に近づいて会話・操作する
4. 既存の GM UI を通じてルールや world state を確認・拡張する

従来の inspector-heavy UI は今も重要ですが、唯一の体験導線ではなく、補助レイヤーとして位置づいています。

## UI レイヤー

repo には現在、UI 的に 2 つの層が見えています。

### 1. ワールドシーン側

`godot-world/scripts/game/` 配下の gameplay script は world snapshot を読み、現在の世界状態をシーン内に反映します。

特に 3D scene 側では、`snapshot["three_d_preview"]` を使って次のような payload を受け取ります。

- `renderables`
- `lighting`
- `gravity`
- `camera`

これにより、scene 固有の任意ロジックよりも、runtime が提供する決定論的な preview contract を中心に描画できます。

### 2. GM / desktop inspector 側

`godot-world/scripts/ui/main_desktop.gd` にある現在の UI シェルは、引き続き次を扱います。

- プレイヤータスク送信
- テンプレート一覧と install
- インストール済みルールの clone
- エンティティと world state の inspection
- ルール関係の確認

この inspector は、専用の別バックエンドを持つのではなく、snapshot からより多くの表示情報を直接導く方向で拡張されています。

## ルールデータと階層

このプロジェクトの中心は、埋め込み gameplay script ではなく **宣言的 rule package** です。

現在の組み込み package 例:

- `hunger.rule.json`
- `sleep.rule.json`
- `health.rule.json`
- `mana_absorption.rule.json`

パッケージモデルの中心は次のファイルです。

- `godot-world/rules/schema/rule_package.schema.json`
- `godot-world/docs/rule_packages.md`
- `godot-world/scripts/integration/runtime_rule_patch_compiler.gd`

UI と runtime はすでに、snapshot データ内のルール階層メタデータを前提にしています。現在使われている代表的な field は次の通りです。

- `resolved_parent_rule_ids` のような解決済み親リンク
- `parent_rule_ids` のような親 ID 系 field
- `requires_rule_kinds` のような要求 capability
- `provides_rule_kinds` のような提供 capability

パッケージ形状は [Rule-Packages-ja](Rule-Packages-ja)、親子ルールや Representation の考え方は [Rule-Model-ja](Rule-Model-ja) を参照してください。

## World snapshot が共有契約

現在のアーキテクチャは、`get_world_snapshot()` を runtime / UI / scene rendering 間の共有契約として使う方向に寄っています。

repo 内で既に使われている重要な snapshot 領域は次の通りです。

- `entities`
- `installed_rules`
- `event_log`
- `three_d_preview`

このため、現状のプロジェクトは scene ごとの密結合ロジック群というより、**data-first な simulation architecture** に近い形になっています。

## 現在の境界

構造自体はかなり整理されていますが、いくつかの能力はまだ完成済み platform guarantee ではなく roadmap 項目です。

- repo 全体の validation フロー整備は継続中です（[Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7)）
- save/load 対応は別 issue で追跡中です（[Issue #8](https://github.com/seeton/ai-world-rule-engine/issues/8)）
- custom rule の review/install UX 強化は別 issue で追跡中です（[Issue #9](https://github.com/seeton/ai-world-rule-engine/issues/9)）
- rule hierarchy / representation の文書化拡張も進行中です（[Issue #49](https://github.com/seeton/ai-world-rule-engine/issues/49)）
- ゲーム内 rule tree overlay や world-order 拡張も別 issue で追跡中です（[Issue #61](https://github.com/seeton/ai-world-rule-engine/issues/61), [Issue #62](https://github.com/seeton/ai-world-rule-engine/issues/62)）

issue 単位の計画は [Roadmap-ja](Roadmap-ja) を参照してください。
