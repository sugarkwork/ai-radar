---
name: "Lobsters"
genre: "other"
url: "https://github.com/lobsters/lobsters"
repo: "lobsters/lobsters"
license: "unknown"
stars: 4889
forks: 1004
open_issues: 231
size_kb: 9991
language: "Ruby"
created: "2012-08-24"
updated: "2026-12-30"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AIExplorerTim/status/2138808933393551851"]
fetched_at: "2027-01-02T11:18:47.208282+00:00"
---

# Lobsters

## 出来ること

- Lobsters本体を動かすRailsコードベース。READMEでは、コードを利用して姉妹サイトを立ち上げられると説明している。

## 目的・背景

- READMEによると、コード公開は透明性への取り組みの一環。主な目的はLobsters自体の動作を理解し、改善すること。

## 依存関係

- READMEはRailsとSQLデータベースを挙げ、本番環境ではSQLiteを使用すると記載。デプロイ例ではHatchboxを利用し、DigitalOceanをホスティング先としている。

## 実行条件

- READMEの手順は、Linuxサーバー上でRuby on Railsを扱えることを前提としている。デプロイ例にはHatchboxのアカウントとホスティングプロバイダー接続、データベース、環境変数などの設定が含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの本番構築例では、リポジトリをフォークしてクローンし、アプリ名とドメインを設定する。その後、Hatchboxでホスティングプロバイダー、サーバー、アプリ、データベースを設定し、README記載の環境変数・プロセス・cronジョブを構成してデプロイする。

## 変更履歴

- 2027-01-02: 初回登録
