# ルールパッケージ

[English version](Rule-Packages)

## rule package とは何か

rule package は、この repo でワールドメカニクスを持ち運び・レビューするための基本単位です。

任意スクリプトを content file に埋め込むのではなく、**構造化 JSON package** と provenance metadata と宣言的 `patch` payload でメカニクスを表現します。

## パッケージの配置場所

- `godot-world/rules/schema/` - schema 契約
- `godot-world/rules/packages/` - 組み込み package
- `godot-world/scripts/integration/` - repository / compiler 側の橋渡しコード
- `godot-world/docs/rule_packages.md` - package workflow の詳細文書

現在の組み込み例:

- `hunger.rule.json`
- `sleep.rule.json`
- `health.rule.json`
- `mana_absorption.rule.json`

## 必須のパッケージ形状

パッケージモデルの中心には、次のような field があります。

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

特に top-level の `patch` object は重要で、runtime 側 compiler や repository helper が実際に消費する payload です。

## 安全性モデル

package は **宣言的** に保たれます。

- 埋め込み GDScript は持たない
- 任意コード実行はしない
- 構造化 operation のみを扱う
- custom draft には人手 review を前提とする

document 済みの operation 系統は次の通りです。

- `upsert_stat`
- `upsert_rule`
- `add_event_binding`
- `add_relation`

また package metadata には、より高位の関係情報として次も持てます。

- `requires_rule_kinds`
- `provides_rule_kinds`
- `install_actions`

より豊かな operation は、現時点では任意ロジックとして直接実行せず、将来の core/runtime 対応まで `deferred_operations` として保持されます。

## プレイヤー / コントリビューターの流れ

現在 document されている基本フローは次の通りです。

1. メカニクスが既存 package で足りるなら **clone**
2. 亜種が必要なら **fork**
3. 適切な土台がないときだけ **新規作成**

システムは次のように振る舞えます。

- `tags` と `match_phrases` で組み込み package をスコアリングする
- 既存 package が合うときは `clone_candidate` を返す
- 新規メカニクスや variant が必要なら `draft_custom_rule_patch` を返す

この draft も同じ safe package 形状を使い、将来の upstream 投稿に向けた provenance field を持てます。

## provenance と community metadata

package は、ローカル変更から将来の upstream 共有まで追跡可能であることを重視しています。

重要な metadata は次の通りです。

- `source_repo`
- `source_ref`
- `forked_from`
- `suggested_pr_target`
- `likes` / `dislikes` / `alternative_package_ids` のような community 情報

これにより、まずはローカル variant を扱いつつ、後で GitHub 的な sync や upstream PR に接続しやすい形を保てます。

## runtime への橋渡し

`res://scripts/integration/runtime_rule_patch_compiler.gd` は、safe package data を現在の runtime が使うシンプルな `rule_patch` 形状へ変換します。

現時点で橋渡し済みなのは主に次です。

- `upsert_stat` からの基本 stat effect
- `upsert_rule` による `tick_delta` 系の rule 更新
- `requires_rule_kinds` / `provides_rule_kinds` / `install_actions` のような階層・install metadata の受け渡し

それ以外の richer operation は、runtime が直接対応するまで `deferred_operations` に残されます。

## wiki 内の関連ページ

- 親子ルール関係や Representation の考え方は [Rule-Model-ja](Rule-Model-ja)
- package が world snapshot flow にどう接続するかは [Architecture-ja](Architecture-ja)
- 階層強化や review UX など今後の計画は [Roadmap-ja](Roadmap-ja)
