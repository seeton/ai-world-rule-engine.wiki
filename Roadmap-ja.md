# ロードマップ

[English version](Roadmap)

このページは、現在 open の issue をもとにバックログを整理した**要約版**です。厳密な scope や acceptance criteria は各 issue 本文を正本として扱ってください。

各 PoC で何をやってきたか、いま何を進めているかをまとめて見たい場合は [PoC-Tracks-ja](PoC-Tracks-ja) を参照してください。

## ドキュメントとワークフロー

| Issue | 主題 | 予定されている成果 |
| --- | --- | --- |
| [#11](https://github.com/seeton/ai-world-rule-engine/issues/11) | Repo-local workspace 文書化と整理 | repo-local workspace 規約を維持し、不要な一時配置を減らす。 |
| [#14](https://github.com/seeton/ai-world-rule-engine/issues/14) | Copilot skill / custom agent | issue / PR 解決向けの repo 専用自動化を追加する。 |
| [#52](https://github.com/seeton/ai-world-rule-engine/issues/52) | 非検証変更の auto-PR ルール | ユーザー側 validation 不要の変更は commit / push / PR まで進める運用を明文化する。 |
| [#54](https://github.com/seeton/ai-world-rule-engine/issues/54) | Copilot auto review merge 方針 | 自動 review が必要な PR は、その完了前に merge しない方針を明文化する。 |
| [#66](https://github.com/seeton/ai-world-rule-engine/issues/66) | alpha 版番号方針 | gameplay/runtime の alpha ラインを PoC4 と分けて文書化する。 |

## 実行系とルールシステム

| Issue | 主題 | 予定されている成果 |
| --- | --- | --- |
| [#1](https://github.com/seeton/ai-world-rule-engine/issues/1) | 基盤統合 | Main scene、autoload、runtime、UI shell、rule library を継続的に整合させる。 |
| [#2](https://github.com/seeton/ai-world-rule-engine/issues/2) | Bootstrap 検証と文書化 | ファイル単位の整合性確認と既知制約の明文化を進める。 |
| [#7](https://github.com/seeton/ai-world-rule-engine/issues/7) | Validation tooling | rule package とファイル整合性の再実行可能なチェックを追加する。 |
| [#8](https://github.com/seeton/ai-world-rule-engine/issues/8) | World snapshot | ワールド状態の save/load を追加する。 |
| [#9](https://github.com/seeton/ai-world-rule-engine/issues/9) | Rule review UI | AI 提案ルールパッチを install 前に確認・承認できる UI を追加する。 |
| [#49](https://github.com/seeton/ai-world-rule-engine/issues/49) | ルール階層と Representation 不変条件 | 親子ルール関係と Representation 前提を project docs で明文化する。 |

## 現在の gameplay / PoC スライス

| Issue | 主題 | 予定されている成果 |
| --- | --- | --- |
| [#45](https://github.com/seeton/ai-world-rule-engine/issues/45) | 物体 / 所有ルール PoC | 物体ルール、所有ルール、親子 rule tree を日本語 UI で実証する。 |
| [#48](https://github.com/seeton/ai-world-rule-engine/issues/48) | PoC2 主導線 + 3D 別導線 | 2D の PoC2 を主導線にしつつ、3D は別 proof path として保持する。 |
| [#60](https://github.com/seeton/ai-world-rule-engine/issues/60) | ゲーム内 Codex 提案 -> GitHub issue PoC | プレイヤー同意後のみ rule 提案を GitHub issue 化する end-to-end flow を実証する。 |
| [#61](https://github.com/seeton/ai-world-rule-engine/issues/61) | ゲーム内 rule tree overlay | 2D / 3D world の両方で T キー overlay を追加する。 |
| [#62](https://github.com/seeton/ai-world-rule-engine/issues/62) | `world-order` 階層 | 現在の runtime と snapshot flow に合う peaceful world-order package 階層を追加する。 |
| [#63](https://github.com/seeton/ai-world-rule-engine/issues/63) | PoC4 の login / credential 方針 | `gh auth login` / `codex login` 前提を維持しつつ、将来 API 連携向けに local-only credential 方針を整理する。 |

## ロードマップの読み方

- wiki の architecture 系ページは **現在の状態** の参照です。
- この roadmap は **今後の計画** の索引です。
- wiki 記述と issue 本文が食い違うときは、計画に関しては issue 本文を優先してください。
