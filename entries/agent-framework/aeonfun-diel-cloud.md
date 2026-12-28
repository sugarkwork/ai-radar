---
name: "Diel Cloud"
genre: "agent-framework"
url: "https://github.com/aeonfun/diel-cloud"
repo: "aeonfun/diel-cloud"
license: "MIT"
stars: 808
language: "JavaScript"
created: "2026-03-04"
updated: "2026-12-27"
forks: 342
open_issues: 0
commits_30d: 82
commit_cadence: "daily"
commits_90d: 100
size_kb: 70860
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は対応CLIを11種とするが、READMEの端末セットアップ節には「ten harnesses」とあり、別のREADME見出しには「eleven harnesses」とあるため、対応数を確定できない。 投稿は対応するプログラミングCLIを11種とする一方、READMEの端末セットアップ節は「any of ten harnesses」、別の見出しは「Support eleven harnesses」と記載しており、数え方を確定できない。投稿にあるSOUL.md・STRATEGY.mdの読み込みや、連続失敗後の自動診断・修復の具体的な条件は、提供されたREADME抜粋だけでは確認できない。実用性・再現性は独立検証していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137474051815944565"]
fetched_at: "2026-12-28T15:34:40.467637+00:00"
---

# Diel Cloud

## 出来ること

- スキルをMarkdownファイルとして定義し、GitHub Actionsで無人実行する仕組み。READMEは、実行ごとの評価やスキルの自己修復機能も説明している。

## 目的・背景

- READMEでは、常時稼働のクラウドサーバーを用意せず、自分のGitHub Actions上でエージェントを実行する構成として案内している。

## 依存関係

- 端末からセットアップする場合はNode.js 20以上とGitHub CLI（gh）が必要。モデル接続も必要で、READMEはサブスクリプショントークン、APIキー、OpenRouterなどの選択肢を挙げている。

## 実行条件

- READMEの案内では、GitHubリポジトリとGitHub Actionsを使う。手動でforkした場合はActionsワークフローを有効にする必要がある。端末での初期化手順は `./diel-cloud init`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の端末手順は、リポジトリをcloneしてNode.js 20以上とGitHub CLIを用意し、`./diel-cloud init`を実行する。その後ダッシュボードでモデルを接続し、スキルを選んで実行する。ブラウザー経由のセットアップ手順もREADMEに案内されている。

## 変更履歴

- 2026-12-28: 初回登録
