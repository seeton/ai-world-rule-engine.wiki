# ワークフロー

[English version](Workflow)

## デフォルトの開発フロー

このリポジトリの標準フローは **issue -> repo-local worktree -> branch -> PR** です。

1. まず GitHub issue を起点にします。
2. `.agent-workspaces/<issue-or-scope>/` に repo-local worktree を作成または再利用します。
3. `feat/<issue>-slug` や `docs/<issue>-slug` のように issue に対応する branch を使います。
4. issue に紐づく PR を作成します。

`CONTRIBUTING.md` では、repo 外やホームディレクトリ配下に余分な clone / checkout を作らないことが明示されています。

## バージョン管理

gameplay/runtime の実装ラインは `0.1.0-alpha.1` から始めます。

対象は、Godot world の本実装に向けた gameplay/runtime 機能です。たとえば:

- `world-order`
- ゲーム内 rule tree 表示
- ルール適用解除と lifecycle controls

PoC4 は並行する PoC として扱い、版番号を進める主基準にはしません。

`1.0.0` までの運用ルール:

1. 大きな gameplay/runtime 機能追加では **minor** を上げる
2. 同じリリース対象の alpha 更新では **alpha.N** を進める
3. バグ修正や保守中心の更新では **patch** を上げる

例:

- `0.1.0-alpha.1`: 最初の alpha
- `0.1.0-alpha.2`: 同じ対象の次の alpha 更新
- `0.2.0-alpha.1`: 次の大きな機能追加を含む alpha

## マルチエージェント前提

この repo は、各エージェントが次を 1 つずつ所有する形を前提にしています。

- 1 issue
- 1 worktree
- 1 branch
- 1 PR

調整役の作業と実装作業は分け、変更箇所が強く衝突するなら同時並行ではなく順番に進めます。

## Repo-local workspace 規約

文書化されている規約は次の通りです。

- 推奨位置は `.agent-workspaces/<issue-or-scope>/`
- scratch artifact は repo-local の ignore 済みパスに置く
- `/Users/seeton`、`~` などホームディレクトリ配下に追加 clone を作らない

この方針は agent guard workflow と整合しており、さらに [Issue #10](https://github.com/seeton/ai-world-rule-engine/issues/10) と [Issue #11](https://github.com/seeton/ai-world-rule-engine/issues/11) で整理が進んでいます。

## ルールパッケージの貢献モデル

ルールパッケージ変更は **clone / fork / upstream** モデルを採ります。

1. 既存メカニクスで足りるなら clone
2. 亜種が必要なら fork
3. 適切な土台がないときだけ新規作成

来歴メタデータは維持します。

- `source_repo`
- `source_ref`
- `forked_from`
- `suggested_pr_target`

## Validation の現状

repo にはパッケージ構造やレビュー期待値の記述がありますが、コントリビューター向けの validation コマンド体系はまだ roadmap 項目です。進捗は [Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7) を参照してください。
