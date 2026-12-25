---
name: "Mailpit"
genre: "other"
url: "https://github.com/axllent/mailpit"
repo: "axllent/mailpit"
stars: 11280
forks: 408
open_issues: 1
size_kb: 4520
language: "Go"
created: "2022-07-29"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 64
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136195960577392831"]
fetched_at: "2026-12-25T05:26:56.264109+00:00"
---

# Mailpit

## 出来ること

- SMTPサーバーで受信したメールをWeb UIで閲覧・検索できる。HTML、テキスト、ヘッダー、添付ファイルの確認や、REST APIを使った統合テストに対応する。HTML互換性、リンク、SMTPエラーのテスト機能も備える。スパムチェックにはSpamAssassinまたはRspamdの稼働が必要。

## 目的・背景

- 開発中のアプリケーションが送信するメールを捕捉し、内容を確認するためのツール。READMEではMailHogに着想を得たと説明されている。

## 依存関係

- READMEによると、単体の静的バイナリまたはDockerイメージで実行できる。スパムチェックには別途SpamAssassinまたはRspamdが必要。

## 実行条件

- Windows、Linux、macOS向けの静的バイナリが案内されている。Dockerイメージは386、amd64、arm64向け。SMTPの既定ポートは1025。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからOSに合う静的バイナリを取得して展開し、Mailpitを起動する。送信アプリケーションのSMTP接続先をMailpitのホストとポート1025に設定し、Web UIで捕捉されたメールを確認する。オプションは `mailpit -h` で確認できる。

## 変更履歴

- 2026-12-25: 初回登録
