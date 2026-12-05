---
name: "monitor"
genre: "other"
url: "https://github.com/monitor-probe/monitor"
repo: "monitor-probe/monitor"
license: "MIT"
stars: 714
language: "Rust"
created: "2026-08-27"
updated: "2026-11-30"
forks: 87
open_issues: 2
commits_30d: 68
commit_cadence: "daily"
commits_90d: 100
size_kb: 947
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるメモリ使用量、agentがポートを待ち受けないこと・指令を実行しないこと、公開ページでIPやホスト名を出力しないこと、ファイルを書き込まないことは、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2120707905834057946"]
fetched_at: "2026-12-05T03:17:53.046639+00:00"
---

# monitor

## 出来ること

- READMEでは、秒単位のリアルタイム監視、Telegramまたは任意のWebhookへの通知（ノード切断、通信量、期限、ログイン）を案内している。公開ページのテーマを変更できるテーマサイトも案内されている。投稿にあるメモリ使用量やagentの安全性に関する記述は、添付READMEでは確認できない。

## 目的・背景

- 自分でホストして監視データを管理する構成として紹介されている。READMEはデータプライバシーの管理を特長に挙げているが、投稿にあるIPやホスト名の扱いについては確認できない。

## 依存関係

- READMEに記載された構成は、Linux上のagentと、axumおよびSQLiteを使うhub。agentとhubはWebSocketおよびJSON-RPC 2.0で通信する。

## 実行条件

- READMEではagentの対象OSをLinuxとしている。hubの詳しい実行条件や必要なバージョンは、添付READMEには記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内するドキュメント（https://monitor-document.pages.dev）でインストール手順を確認する。テーマはテーマサイト（https://monitor-themes.pages.dev）でプレビューし、アドレスをコピーしてパネルから導入する。

## 変更履歴

- 2026-12-05: 初回登録
