# AI World Rule Engine Wiki 日本語版

**英語版を正本**とし、日本語版は可能な範囲で追従します。  
[English version](Home)

## これはどんなゲーム？

このリポジトリが目指しているのは、**Godot 4 ベースのシミュレーション sandbox** です。プレイヤーが「世界で何を起こしたいか」「どんな仕組みを追加したいか」を入力し、ルールパッケージを導入または作成し、その結果として世界やキャラクターがどう変化するかを観察します。

かなり単純化すると、次の流れです。

- プレイヤーがやりたいことや仕組みの案を出す
- システムが対応するルールを提案または導入する
- シミュレーションがそのルールを world state に反映する
- 結果を見ながら、ルールを複製したり調整したりして発展させる

現状は、完成済みのゲーム本編というより **デスクトップシェル / ゲームプレイ試作** に近い段階です。

## プロジェクト概要

`ai-world-rule-engine` は、**データ駆動のルールパッケージ**と**決定論的なデスクトップ実行系**を軸にした Godot 4 ベースのワールドシミュレーションです。

- アクティブな本体: [`godot-world/`](https://github.com/seeton/ai-world-rule-engine/tree/main/godot-world)
- リポジトリ概要: [`README.md`](https://github.com/seeton/ai-world-rule-engine/blob/main/README.md)
- コントリビュート手順: [`CONTRIBUTING.md`](https://github.com/seeton/ai-world-rule-engine/blob/main/CONTRIBUTING.md)
- ルールパッケージ仕様: [`godot-world/docs/rule_packages.md`](https://github.com/seeton/ai-world-rule-engine/blob/main/godot-world/docs/rule_packages.md)

リポジトリ直下の旧 Node アプリはレガシー資産であり、この wiki では主実行系として扱いません。

## 主要テーマ

1. **Godot 4 デスクトップ実行系**。`WorldState` は autoload singleton として動作します。
2. **安全な宣言的ルールパッケージ**。埋め込みスクリプトではなく JSON で管理します。
3. **issue 駆動開発**。`.agent-workspaces/` 配下の repo-local worktree を使います。

## バージョン管理

gameplay/runtime の実装ラインは `0.1.0-alpha.1` から始めます。

この版番号は、Godot world 側の機能実装を対象に進みます。現在の代表例は次の通りです。

- `world-order`
- ゲーム内の rule tree 表示
- ルール適用解除と関連する lifecycle controls

PoC4 は並行する proof-of-concept です。alpha 版番号そのものを進める基準にはしません。

`1.0.0` までは `0.x.y` の SemVer 風ルールで管理します。

- 大きな gameplay/runtime 機能追加では **minor** を上げる  
  例: `0.1.0-alpha.2` -> `0.2.0-alpha.1`
- 同じリリース対象の alpha 更新では **prerelease suffix** を上げる  
  例: `0.1.0-alpha.1` -> `0.1.0-alpha.2`
- バグ修正や保守中心の更新では **patch** を上げる  
  例: `0.1.0` -> `0.1.1`

## まず読むページ

- [Architecture-ja](Architecture-ja)
- [Workflow-ja](Workflow-ja)
- [Roadmap-ja](Roadmap-ja)

## 現在のリポジトリ構成

- `godot-world/project.godot` - Godot プロジェクトの入口
- `godot-world/scenes/Main.tscn` - デスクトップシェルのメインシーン
- `godot-world/scripts/core/` - ワールド状態とシミュレーション実行系
- `godot-world/scripts/ui/` - デスクトップ UI シェル
- `godot-world/rules/schema/` - ルールパッケージ schema
- `godot-world/rules/packages/` - 組み込みルールパッケージ

## この wiki の扱い

この wiki は、既存ドキュメントと GitHub issue をもとに作成しています。内容は次の 2 種類を分けて整理します。

- **現時点で repo から確認できる事実**
- **open issue による今後の計画**

今の構成は [Architecture-ja](Architecture-ja)、今後の計画は [Roadmap-ja](Roadmap-ja) を参照してください。
