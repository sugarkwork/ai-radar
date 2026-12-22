---
name: "SocialClaw"
genre: "agent-framework"
url: "https://github.com/ndesv21/socialclaw"
repo: "ndesv21/socialclaw"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。元投稿のGrok BotとSocialClawの同一性、投稿にある6エージェントの成果や承認方式はREADMEで確認できない。SocialClawのCLI実行には有効な試用または有料プランが必要。料金額はREADMEに記載なし。"
stars: 118
forks: 34
open_issues: 1
size_kb: 6861
language: "JavaScript"
created: "2026-03-20"
updated: "2026-10-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fleyta88/status/2121913071278973254"]
fetched_at: "2026-12-21T11:09:26.176413+00:00"
---

# SocialClaw

## 出来ること

- READMEによると、複数のSNSへの投稿予約、メディアのアップロード、スケジュールの検証・プレビュー、下書きの公開、投稿状況や分析情報の取得ができる。MCPサーバーも提供される。

## 目的・背景

- AIエージェントからホスト型SocialClawサービスを利用し、接続済みSNSアカウントの公開作業を管理するためのCLIと連携素材。

## 依存関係

- CLIの導入にはnpmを使用する。ホスト型サービスのワークスペース、APIキー、有効な試用または有料プランが必要。MCP連携では対応クライアントとnpxを使用できる。

## 実行条件

- CLIはSocialClawのデプロイ済みワークスペースにAPIキーで接続する。OSやNode.jsの最低バージョンは添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は `npm install -g socialclaw`、`socialclaw login`、`socialclaw accounts list --json`。ログイン画面でアカウント接続、APIキー作成、プラン有効化を行う。予約ファイルを用意したら `socialclaw campaigns preview -f schedule.json --json` と `socialclaw validate -f schedule.json --json` で確認する。公開操作を伴う適用は `socialclaw apply -f schedule.json --json`。

## 変更履歴

- 2026-12-22: 初回登録
