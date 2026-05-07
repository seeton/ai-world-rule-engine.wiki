# ワークフロー

[English version](Workflow)

## デフォルトのリポジトリフロー

このリポジトリの標準フローは **issue -> repo-local worktree -> branch -> PR** です。

1. まず GitHub issue を起点にします。
2. `.agent-workspaces/issue-<number>/` に repo-local worktree を作成または再利用します。
3. shared code を触る前に issue / worktree の組を claim します。
4. `feat/<issue>-slug` や `docs/<issue>-slug` のように issue に対応する branch を使います。
5. issue に紐づく PR を作成します。

`CONTRIBUTING.md` では、repo 外やホームディレクトリ配下に余分な clone / checkout を作らないことが明示されています。

## Guard 付き worktree 運用

この repo では、マルチエージェント前提で安全に進めるための guard workflow が文書化されています。

代表的なコマンドは次の通りです。

```bash
bash scripts/worktree.sh ensure <issue-number> <branch-name>
bash scripts/agent_guard.sh claim-issue <issue-number> .agent-workspaces/issue-<number>
bash scripts/agent_guard.sh status
```

PR に更新を push する前には、その PR の ownership も claim する運用が記載されています。

また、次のような排他的に扱うべき操作は `bash scripts/agent_guard.sh run-exclusive ...` を通す前提です。

- `git checkout`
- `git clean`
- `npm install`
- server 起動コマンド

この方針は [Issue #10](https://github.com/seeton/ai-world-rule-engine/issues/10)、[Issue #11](https://github.com/seeton/ai-world-rule-engine/issues/11)、[Issue #27](https://github.com/seeton/ai-world-rule-engine/issues/27) と整合しています。

## Godot の起動フロー

Godot 作業では、repo root 直下ではなく issue worktree 側から起動するフローが文書化されています。

```bash
bash scripts/launch_godot.sh <issue-number>
```

便利な派生例:

- `bash scripts/launch_godot.sh <issue-number> --dry-run`
- `bash scripts/launch_godot.sh <issue-number> -- --editor`

これにより、起動対象を claim 済み worktree と現在の issue scope に揃えられます。

## 文書変更の進め方

repo の workflow 文書では、**ユーザー側 validation を必要としない変更は、local edit で止めず commit / push / PR まで進める** ことも明記されています。

特に該当するのは次のような変更です。

- ドキュメント
- 非対話的な code / config 更新
- プレイヤー側確認を必要としない変更

ただし GitHub wiki は PR の対象 repo とは別の wiki repo で管理されるため、実務上は wiki repo 側で通常の git commit / push を行って公開します。

## review / merge 方針

対象 workflow が Copilot の自動 review を前提にしている場合、その PR は **自動 review が完了するまで merge しない** 方針です。

一方で、自動 review が未設定または利用不可の PR では、通常の human review と merge 判断に従います。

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

パッケージ側の詳細は [Rule-Packages-ja](Rule-Packages-ja) を参照してください。

## バージョン管理

document 済みの gameplay/runtime 実装ラインは **`0.1.0-alpha.1`** から始まります。

- 大きな gameplay/runtime 機能追加では **minor** を上げる
- 同じ対象リリースの次の反復では **alpha suffix** を進める
- バグ修正や保守中心では **patch** を上げる
- PoC4 の Codex 連携は **並行する PoC** として扱い、alpha 版番号を進める主基準にはしない

## Validation の現状

repo にはパッケージ構造や review 期待値の記述がありますが、コントリビューター向け validation コマンド体系はまだ roadmap 項目です。進捗は [Issue #7](https://github.com/seeton/ai-world-rule-engine/issues/7) を参照してください。
