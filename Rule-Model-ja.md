# ルールモデル

[English version](Rule-Model)

## なぜルールを階層的に扱うのか

このプロジェクトでは、すべてのルールを独立した flat toggle としては扱いません。

あるルールが土台や capability を提供し、その上に別のルールが依存して成立する前提があるため、repo では **親ルール**、**子ルール**、rule tree 表示という考え方が出てきます。

## 親子ルールの不変条件

現在 document されている不変条件は次の通りです。

- ルールは親ルールと子ルールを持てる
- 子ルールは、必要な親ルールがすべて適用済みになってからでないと適用できない
- 子ルールは複数の親ルールに依存できる

つまり、このルール系は単なる独立効果の一覧というより、capability graph に近いモデルです。

## 現在の repo で階層がどう露出しているか

現在の UI / runtime flow は、すでに snapshot や rule data 内の階層メタデータを前提にしています。

代表的な field は次の通りです。

- `resolved_parent_rule_ids`
- `parent_rule_ids`
- `requires_rule_kinds`
- `provides_rule_kinds`

現在の desktop / GM inspector は次を行えます。

- 解決済みの親 ID があれば、それを使って tree を組み立てる
- 直接親リンクが未解決でも、required/provided kind を使って補助表示する
- 古い snapshot や情報の薄い snapshot では、flat list / detail view を維持する

## Representation

project docs では、ルール表示物・内部参照の考え方を **Representation** と呼んでいます。

重要なのは、**ワールド内に明確な見た目がないルールでも、内部的な representation は存在する前提** だという点です。

この前提が必要なのは、次のような理由からです。

- ルールによっては world 内に見える効果や proxy を持つ
- 一方で gravity のように、専用の visible mesh / sprite を持たず挙動だけ変えるルールもある
- それでも rule tree、inspector、将来の overlay では、そのルールを安定して参照できる必要がある

そのため、この project では「visible object がない」ことと「内部 representation がない」ことを同一視しません。

## 現在の方向を示す具体例

既存 issue 群には、意図している階層モデルの具体例が表れています。

- object 系ルールが capability を提供し、ownership 系ルールがそれを要求する
- より大きな `world-order` ルールは、バラバラな one-off patch ではなく親子階層として設計される予定
- ゲーム内 rule tree overlay も、inspector だけでなく gameplay 中に同じ関係を見せる方向で進んでいる

参照:

- [Issue #45](https://github.com/seeton/ai-world-rule-engine/issues/45)
- [Issue #48](https://github.com/seeton/ai-world-rule-engine/issues/48)
- [Issue #49](https://github.com/seeton/ai-world-rule-engine/issues/49)
- [Issue #61](https://github.com/seeton/ai-world-rule-engine/issues/61)
- [Issue #62](https://github.com/seeton/ai-world-rule-engine/issues/62)

## package / runtime との関係

- [Rule-Packages-ja](Rule-Packages-ja) では、この階層 metadata が宣言的 package data にどう載るかを説明しています。
- [Architecture-ja](Architecture-ja) では、snapshot-driven な UI / scene layer がどうそれを消費するかを説明しています。
- [Roadmap-ja](Roadmap-ja) では、このモデルをさらに広げる open issue を追えます。
