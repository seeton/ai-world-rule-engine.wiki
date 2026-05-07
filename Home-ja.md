# AI World Rule Engine Wiki 日本語版

**英語版と日本語版を可能な範囲で並行更新**します。
[English version](Home)

## これはどんなプロジェクト？

このプロジェクトが目指しているのは、**Godot 4 ベースのワールドシミュレーション sandbox** です。

プレイヤーが「世界で何を起こしたいか」「どんな仕組みを追加したいか」を入力し、その要求に対応するルールパッケージを提案・導入し、世界やキャラクターや物体がどう変わるかを観察していきます。

かなり平たく言うと、次の流れです。

- プレイヤーが起こしたいことを言う
- システムがそれをルールに変換・提案する
- シミュレーションが world state を更新する
- 結果を見て、ルールを増やしたり調整したりする

現状は完成済みのゲーム本編ではなく、**試作ラインのプロジェクト**です。ただし、すでに playable scene、GM 経由の inspection 導線、rule package のデータ駆動フローまでは repo から確認できます。

## 現在の体験をひとことで言うと

`ai-world-rule-engine` は、[`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world) 配下の Godot プロジェクトを中心に進んでいます。

今の repo には大きく 3 つの層があります。

1. **playable world 導線**: `scenes/Main.tscn` から始まるゲーム側の導線
2. **GM / inspector 導線**: ルール・エンティティ・world state を確認する現在の UI
3. **データ駆動ルール導線**: 任意スクリプトではなく宣言的 JSON rule package でメカニクスを扱う流れ

リポジトリ直下の旧 Node アプリはレガシー資産であり、この wiki では主実行系として扱いません。

## まず読むページ

- [Architecture-ja](Architecture-ja)
- [Workflow-ja](Workflow-ja)
- [PoC-Tracks-ja](PoC-Tracks-ja)
- [Rule-Packages-ja](Rule-Packages-ja)
- [Rule-Model-ja](Rule-Model-ja)
- [Roadmap-ja](Roadmap-ja)

## 現在のリポジトリ構成

- `godot-world/project.godot` - Godot プロジェクトの入口
- `godot-world/scenes/Main.tscn` - 現在のメインシーン
- `godot-world/scripts/core/` - `WorldState`、runtime、template の中核
- `godot-world/scripts/ui/` - GM / desktop inspector UI
- `godot-world/scripts/game/` - ワールド側の gameplay script
- `godot-world/rules/schema/` - ルールパッケージ schema
- `godot-world/rules/packages/` - 組み込み rule package
- `godot-world/docs/` - repo 側の詳細文書

## バージョン管理方針

document 済みの gameplay/runtime 実装ラインは **`0.1.0-alpha.1`** から始まります。

- alpha ラインは、rule hierarchy、overlay、lifecycle control、world-order 系のような **本筋の gameplay/runtime 機能** を対象に進めます。
- PoC4 の Codex 連携は **並行する PoC** として扱い、alpha 版番号を進める主基準にはしません。
- `1.0.0` までの運用は次の通りです。
  - 大きな gameplay/runtime 機能追加では **minor** を上げる
  - 同じ対象リリースの継続 alpha では **alpha suffix** を上げる
  - バグ修正や保守中心では **patch** を上げる

## この wiki の扱い

この wiki は、次の情報源をもとに整理しています。

- repo から確認できる現在の事実
- repo の workflow 文書
- GitHub の open issue で追跡している今後の計画

**現在の構成**は [Architecture-ja](Architecture-ja)、[Rule-Packages-ja](Rule-Packages-ja)、[Rule-Model-ja](Rule-Model-ja) を参照してください。
**各 PoC でやってきたこと / 進行中のこと**は [PoC-Tracks-ja](PoC-Tracks-ja) を参照してください。
**今後の計画**は [Roadmap-ja](Roadmap-ja) を参照してください。
