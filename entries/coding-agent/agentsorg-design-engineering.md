---
name: "design-engineering"
genre: "coding-agent"
url: "https://github.com/AgentsORG/design-engineering"
repo: "AgentsORG/design-engineering"
license: "MIT"
stars: 41
language: "JavaScript"
created: "2026-11-10"
updated: "2026-11-13"
forks: 9
open_issues: 0
commits_30d: 36
commit_cadence: "daily"
commits_90d: 75
size_kb: 55249
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:32:31.686564+00:00"
---

# design-engineering

## 出来ること

- READMEによると、コーディングエージェントにUIデザインの知識を読み込ませるスキルグラフ、13の専門エージェント、複数モデルによるデザイン評価会議、採点ツール、ベンチマークを提供します。Claude Code、Codex、Cursor、Gemini CLI、OpenCodeで利用できると説明されています。これらはREADME記載の機能説明で、独立した動作検証ではありません。

## 目的・背景

- UIの細部に関する設計知識をコーディングエージェント向けにまとめ、エージェントがデザインを確認・評価できるようにするプロジェクトです。READMEでは、複数のデザイン資料やガイドライン、47本のローンチ動画のフレーム単位の計測を参照元として挙げています。

## 依存関係

- スキル単体の導入例は `npx skills add AgentsORG/design-engineering` です。すべてを導入するスクリプトでは、環境にあるハーネスに応じてスキル、プラグイン、エージェント、デザインチェック用フックを導入するとREADMEにあります。eve MCPサーバーと関連スキルは任意です。

## 実行条件

- READMEはClaude Code、Codex、Cursor、Gemini CLI、OpenCodeを利用先として列挙しています。Claude Codeプラグインの導入にはClaude Code 2.1.275以降が必要と記載されています。ハーネスごとの機能差があり、Codexのフックはまだ接続されていないとの説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スキルを導入する場合は `npx skills add AgentsORG/design-engineering` を実行し、利用中のエージェントで `/design-engineering` を入力します。READMEには全機能のインストーラーとしてmacOS/Linux向け `curl -fsSL https://raw.githubusercontent.com/AgentsORG/design-engineering/main/install.sh | bash`、Windows向け `irm https://raw.githubusercontent.com/AgentsORG/design-engineering/main/install.ps1 | iex` も掲載されています。変更内容を事前確認するには `--dry-run`（Windowsでは `-DryRun`）を付けます。

## 変更履歴

- 2026-12-04: 初回登録
