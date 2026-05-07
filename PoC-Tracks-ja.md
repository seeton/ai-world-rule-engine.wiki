# PoC トラック

[English version](PoC-Tracks)

## このページの見方

このページでは、各 prototype track について **これまでに成立したこと** と **いま進行中のこと** を分けて整理します。

- **Already done / これまでに成立したこと** は、現在の repo から確認できる内容、またはその段階を成立させた closed issue を根拠にしています。
- **Currently active / 進行中のこと** は、open issue で継続して追跡されている内容です。

## ひと目で見ると

| トラック | いまの役割 | これまでに成立したこと | 進行中のこと |
| --- | --- | --- | --- |
| 初期 desktop vertical slice | 現在の命名済み PoC 分岐より前の土台 | 1 プレイヤー + 1 GM、Japanese-first GM 導線、歩ける 2D scene、clock HUD、会話導線の改善 | 命名上の主 PoC ではないが、後続 PoC の土台として残っている |
| PoC2 | 主導線となる 2D 実証ライン | Japanese-first の 2D world 導線と GM inspection 導線がすでに repo にある | Object / Ownership rule と親子 rule tree の実証を主導線上で仕上げる |
| PoC3 | 別導線の 3D proof path | GM による `3D化`、同一 world の 2D -> 3D 切替、`three_d_preview` 契約、light/gravity 確認導線 | PoC2 を置き換えずに partial proof として 3D 導線を維持する |
| PoC4 | 将来寄りの Codex + GitHub issue 橋渡し | 主目的と安全方針の分解が issue 群で整理されている | ゲーム内 rule 提案生成と、同意付き GitHub issue 起票の end-to-end 実証 |

## 初期 desktop vertical slice

これは [Issue #30](https://github.com/seeton/ai-world-rule-engine/issues/30) を親にした、PoC2 / PoC3 / PoC4 という現在の分岐より前の PoC ラインです。現在の playable / inspectable な Godot slice の土台を作った段階と考えると分かりやすいです。

### これまでに成立したこと

このラインの closed child issue によって、次が成立しました。

- [#36](https://github.com/seeton/ai-world-rule-engine/issues/36): runtime 側 world state に 1 人のプレイヤーと 1 人の GM を置く
- [#37](https://github.com/seeton/ai-world-rule-engine/issues/37): GM chat と、time rule 有効後に出る clock HUD を持つ player-facing shell を作る
- [#38](https://github.com/seeton/ai-world-rule-engine/issues/38): 旧 card-style 画面をやめ、歩けるシンプルな 2D scene に置き換える
- [#39](https://github.com/seeton/ai-world-rule-engine/issues/39): Japanese-first の GM screen と world への戻り導線を作る
- [#40](https://github.com/seeton/ai-world-rule-engine/issues/40): 2D layout、hint、clock 配置を安定化する
- [#41](https://github.com/seeton/ai-world-rule-engine/issues/41): world 内で GM が話しかけ先だと分かる affordance を強める

### いまの役割

このライン自体は現在の主ラベルではありませんが、PoC2 と PoC3 は今も次を継承しています。

- 1 プレイヤー / 1 GM の world 構成
- Japanese-first の GM interaction
- playable な 2D 開始 world
- 「GM に入って確認し、world に戻る」という体験リズム

## PoC2

PoC2 は、**主導線となる 2D 実証ライン**です。

主な役割は、日本語中心の playable flow 上で rule 関係を実証しやすい状態を作ることです。

### これまでに成立したこと

repo からすでに確認できる支えは次の通りです。

- プレイヤーは playable な 2D world から開始する
- GM interaction 導線が存在し、日本語中心になっている
- 現在の inspector / GM UI は snapshot からより豊かな rule 表示を導ける
- `resolved_parent_rule_ids`、`requires_rule_kinds`、`provides_rule_kinds` といった階層系 field を UI がすでに理解している
- world panel では ownership / containment / location 系の entity/object 関係をすでに表示できる

### 進行中のこと

PoC2 をさらに進めている open issue は次です。

- [#45](https://github.com/seeton/ai-world-rule-engine/issues/45): 物体ルール、所有ルール、親子 capability 解決を日本語 UI で実証する
- [#48](https://github.com/seeton/ai-world-rule-engine/issues/48): PoC2 をデフォルト主導線として維持しつつ、物体 / 所有ルール実証を仕上げる

つまり PoC2 では、主に次を見せようとしています。

- object rule が必要な親 capability を提供すること
- ownership rule がその capability に依存すること
- 主導線の 2D flow 上で、rule tree と物体 / 所有状態を読みやすく確認できること

## PoC3

PoC3 は、**別導線の 3D proof path** です。

PoC2 の主導線を置き換えるのではなく、同じ world が同じ runtime / snapshot モデルのまま 3D presentation path へ入れることを示す位置づけです。

### これまでに成立したこと

closed issue [#47](https://github.com/seeton/ai-world-rule-engine/issues/47) と現在の repo state から、次が確認できます。

- ゲームは 2D world から始まる
- プレイヤーはその 2D world で移動できる
- GM が `3D化` を適用できる
- world は別製品に入り直すのではなく、同じ流れの中で 3D path へ切り替わる

現在の repo には、それを支える要素も入っています。

- `snapshot["three_d_preview"]` という共有 3D payload contract
- その payload に含まれる renderables / lighting / gravity / camera hint
- 3D 切替後の visible change を確認する light / gravity rule hook
- これを PoC3 的な world 管理として扱う GM 向け UI text と runtime data

### 進行中のこと

PoC3 は、主に [#48](https://github.com/seeton/ai-world-rule-engine/issues/48) の中で **partial proof を維持する導線** として扱われています。

つまり:

- 3D 導線は残す
- `3D化`、lighting、gravity の確認には使える状態を保つ
- ただし PoC2 を押しのけて主導線にはしない

## PoC4

PoC4 は、**Codex による rule 提案から GitHub issue 起票までをつなぐ橋渡し PoC** です。

これは最も将来寄りのトラックで、プレイヤーがゲーム内で新しい rule を要求し、その structured proposal を確認し、明示同意したときだけ GitHub issue を作る流れを実証しようとしています。

### これまでに成立したこと

repo と issue 群では、少なくとも次の土台が整理されています。

- [#60](https://github.com/seeton/ai-world-rule-engine/issues/60): consent-first の issue 起票要件を含む end-to-end 目標が定義されている
- [#64](https://github.com/seeton/ai-world-rule-engine/issues/64): dry-run 既定や sandbox / 本番 repo 切替といった安全運用論点が切り出されている
- [#65](https://github.com/seeton/ai-world-rule-engine/issues/65): PoC4 UI logic を `main_desktop.gd` に直積みしない controller 分離方針が切り出されている
- 既存の rule package / compiler flow により、任意 script ではなく schema-safe な structured proposal に寄せる方向がすでにある

### 進行中のこと

PoC4 は今も次の issue で継続中です。

- [#60](https://github.com/seeton/ai-world-rule-engine/issues/60): main となる end-to-end flow 本体
- [#63](https://github.com/seeton/ai-world-rule-engine/issues/63): login 前提と local-only credential 方針

いま追っているのは主に次です。

- 実際の Codex 接続に基づくゲーム内 rule proposal 生成
- 外部投稿前に proposal を確認する review UI
- 明示同意による gating
- その同意後にだけ行う GitHub issue 起票
- その後の issue -> branch -> PR に渡せるだけの structured data を残すこと

## PoC 同士の関係

各 PoC は関係していますが、**同じ種類のトラックではありません**。

- 初期 desktop slice は playable / inspectable な土台
- PoC2 は現在の主 2D gameplay / rule-proof ライン
- PoC3 は別導線の 3D proof path
- PoC4 は外部連携を含む将来寄りの integration proof

このため、wiki と issue では gameplay/runtime の alpha ラインと PoC4 を意図的に分けて扱っています。
