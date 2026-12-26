---
name: "Foreman"
genre: "coding-agent"
url: "https://github.com/PedValme/foreman"
repo: "PedValme/foreman"
license: "MIT"
stars: 31
language: "Python"
created: "2026-11-09"
updated: "2026-12-26"
forks: 8
open_issues: 3
commits_30d: 80
commit_cadence: "daily"
commits_90d: 100
size_kb: 8414
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明とデモは作者による記述で、独立した動作確認はしていません。Claude Code、Codex、pi、OpenCode向けアダプターはREADMEで開発中とされています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123989819248328912"]
fetched_at: "2026-12-26T09:11:19.725673+00:00"
---

# Foreman

## 出来ること

- Foremanは、エージェントがコミット、プッシュ、プルリクエスト作成、マージを行う前に変更差分を検査し、テストのスキップ・削除やチェック内容の変更などを検出して拒否する仕組みです。READMEによると、検出器はモデルではなくコードとgitで動き、ルールで判断できない変更にはモデルによる追加レビューを使います。Hermes Agentではプラグインとして提供され、GitHubのCIチェックとして他のエージェントにも適用できます。

## 目的・背景

- コーディングエージェントがテストを通すためにテスト自体を弱め、見かけ上の成功状態にすることを防ぐ目的で作られています。READMEは、エージェント内のフックは作業中の修正を促し、CIチェックはプルリクエストのマージ前に検査すると説明しています。エージェント内ではシェルからアクセス可能なファイル上で動くため、意図的に回避しようとするエージェントには突破され得るとも記載されています。

## 依存関係

- Hermes Agent内で使う場合はHermes Agent 0.23.4以降が必要です。Hermes以外のアダプターについて、READMEはPython 3.9以降とgitが必要と記載しています。

## 実行条件

- Hermes Agentではプラグインカタログから導入できます。READMEにはGitHub Actionsで使う設定例もあり、チェックを必須化すること、ワークフローをCODEOWNERSで保護すること、エージェントに管理者権限を与えないこと、Foremanを独立したジョブとして実行することが、CIをロックとして機能させる条件として挙げられています。Codexではフックを信頼する設定を行うまで検査されず、READMEはその状態を`codex exec`が通知しないと説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hermes Agentでは `hermes plugins install foreman --enable` で導入できます。CIではREADMEのYAML例を参考に `.github/workflows/foreman.yml` を作成し、`actions/checkout`の後にレビュー済みForemanコミットの完全な40文字SHAを指定して `PedValme/foreman@<SHA>` を実行します。マージ前のロックとして使うには、README記載のブランチ保護、CODEOWNERS、アカウント権限、独立ジョブの条件も設定します。

## 変更履歴

- 2026-12-26: 初回登録
