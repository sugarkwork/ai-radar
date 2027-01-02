---
name: "bors"
genre: "other"
url: "https://github.com/rust-lang/bors"
flags: ["unverified"]
risk_notes: "入力された投稿抜粋にはborsの名前や説明がなく、投稿内での紹介内容との対応は確認できない。"
repo: "rust-lang/bors"
stars: 209
forks: 76
open_issues: 14
size_kb: 4567
language: "Rust"
created: "2022-11-14"
updated: "2026-12-29"
archived: false
license: "Apache-2.0"
commits_30d: 79
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139134590510068170"]
fetched_at: "2027-01-02T14:38:06.829452+00:00"
---

# bors

## 出来ること

- Rust製のGitHub bot。READMEにはPRのtryビルド、autoビルド、rollup向けのunrolled buildを扱うブランチ運用が記載されている。

## 目的・背景

- READMEは、borsをhomu実装のRustによる書き直しと説明している。

## 依存関係

- 設定項目としてデータベース接続先があり、対応するDBはPostgreSQLのみとREADMEに記載されている。GitHub AppのID・秘密鍵・webhook secretも必須設定。

## 実行条件

- READMEに記載された設定ではGitHub Appの認証情報とwebhook secretが必須。GitHub OAuth app、Zulip、AWS関連の設定は用途に応じた項目として掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリのmainブランチ直下にrust-bors.tomlを追加し、GitHub Appをインストールして権限とwebhook eventsを設定する。README指定のautomation/bors/tryおよびautomation/bors/autoブランチへのpushでCIを設定し、botに所定のtry/autoブランチへのpush権限を付与する。rollup用の[unroll]設定を使う場合はtry-perf系ブランチのCIも設定する。

## 変更履歴

- 2027-01-02: 初回登録
