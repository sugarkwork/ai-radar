---
name: "hermes-x-bookmarks"
genre: "agent-framework"
url: "https://github.com/winchxyz/hermes-x-bookmarks"
repo: "winchxyz/hermes-x-bookmarks"
license: "MIT"
stars: 66
language: "Python"
created: "2026-11-08"
updated: "2026-11-09"
forks: 6
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 27
size_kb: 1889
archived: false
flags: ["unverified"]
risk_notes: "実際のX API接続、料金、各エクスポート先での動作は確認していない。X API利用には利用者自身のXアプリと従量課金が必要とREADMEに記載されている。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121453100183523426"]
fetched_at: "2026-12-13T13:31:08.502823+00:00"
---

# hermes-x-bookmarks

## 出来ること

- 公式READMEでは、Hermes AgentプラグインとしてXブックマークを同期し、利用者のHermesモデルで分類して、デスクトップ看板、Obsidian、Notion、Google Docsへ出力すると説明されている。週次ダイジェストの作成・チャットへの配信、項目をタスク化する機能、投稿からHermesスキルの下書きを作る機能も記載されている。これらはREADME上の機能説明で、ここでは実動作を確認していない。

## 目的・背景

- READMEは、Xのブックマークを分類・整理し、複数の出力先で参照できるようにするプラグインとして説明している。投稿本文は命令ではなくデータとしてモデルに渡す、と記載されている。

## 依存関係

- Hermes Agentと、ブックマークを取得する利用者自身のX開発者アプリが必要。Notion出力にはHermesのNotionコネクター（または代替のNotion接続トークン）、Google Docs出力にはGoogle Docs APIとOAuthクライアント設定が必要とREADMEに記載されている。

## 実行条件

- READMEの手順では、XアプリをPay-per-useプランで作成し、Read権限を設定してAPI Key、API Key Secret、Access Token、Access Token Secretを発行し、Hermesの.envに設定する。次に `hermes plugins install winchxyz/hermes-x-bookmarks --enable` と `hermes xbm whoami` を実行し、`hermes xbm sync`、`hermes xbm classify --all`、`hermes xbm export` で同期・分類・出力する。WindowsではHermesの設定場所として `%LOCALAPPDATA%\hermes\.env` が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. X開発者アプリをPay-per-useで作成し、Read権限を設定して4つの認証値を発行する。2. 4値をHermesの.envに `XBM_X_API_KEY`、`XBM_X_API_SECRET`、`XBM_X_ACCESS_TOKEN`、`XBM_X_ACCESS_TOKEN_SECRET` として設定する。3. `hermes plugins install winchxyz/hermes-x-bookmarks --enable` を実行する。4. `hermes xbm whoami` で認証を確認し、`hermes xbm sync`、`hermes xbm classify --all`、`hermes xbm export` を実行する。これはREADME掲載手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-13: 初回登録
