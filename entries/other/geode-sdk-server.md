---
name: "Geode Server"
genre: "other"
url: "https://github.com/geode-sdk/server"
repo: "geode-sdk/server"
license: "BSL-1.0"
stars: 33
language: "Rust"
created: "2024-01-02"
updated: "2026-12-28"
forks: 17
open_issues: 6
commits_30d: 68
commit_cadence: "daily"
commits_90d: 100
size_kb: 2131
archived: false
flags: ["unverified"]
risk_notes: "投稿本文はGROWIとLeedの脆弱性ニュースで、このリポジトリの説明ではありません。投稿とリポジトリの関連性は確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137477530810540515"]
fetched_at: "2026-12-28T16:30:09.783359+00:00"
---

# Geode Server

## 出来ること

- Geode SDKがmod情報を取得するGeode Index APIのサーバーです。READMEにはAPIドキュメントとOpenAPI仕様へのリンクがあります。

## 目的・背景

- Geode Index向けのサーバーとして説明されています。

## 依存関係

- PostgreSQL 17以降が必要です。ソースからビルドする場合はRust stable toolchainが必要です。

## 実行条件

- Dockerでのホスティング、またはソースからの実行に対応するとREADMEにあります。Docker実行例ではDATABASE_URLの設定が必要です。アップロードファイルを保持する場合は/app/storageへの永続ボリューム設定も必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例に従い、PostgreSQL接続先をDATABASE_URLに設定してGHCRのgeode-sdk/serverイメージを起動します。マイグレーションは起動時に自動実行されます。ソースから実行する場合の記載はcargo buildです。

## 変更履歴

- 2026-12-28: 初回登録
