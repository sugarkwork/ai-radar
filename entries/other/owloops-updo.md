---
name: "Updo"
genre: "other"
url: "https://github.com/Owloops/updo"
repo: "Owloops/updo"
license: "MIT"
stars: 1153
language: "Go"
created: "2023-12-26"
updated: "2026-12-24"
forks: 66
open_issues: 1
commits_30d: 20
commit_cadence: "daily"
commits_90d: 53
size_kb: 24749
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2124686371189047638"]
fetched_at: "2026-12-27T06:49:33.313184+00:00"
---

# Updo

## 出来ること

- 公式READMEでは、複数URLの稼働率・応答時間・SSL証明書の有効期限を監視できると説明されています。Webhook通知に対応し、SlackとDiscordは自動判別・整形されます。Prometheus形式で出力し、Grafanaのダッシュボードや長期保存に利用できます。AWS Lambdaを使った13リージョンからの監視機能も記載されています。これらはREADMEに記載された機能説明で、独立した動作検証は行っていません。

## 目的・背景

- READMEは、ウェブサイトの稼働状況、応答性能、SSL証明書の期限をコマンドラインから監視するツールとしてUpdoを紹介しています。

## 依存関係

- READMEにはGo 1.27以降でのインストール方法が記載されています。マルチリージョン監視ではAWS Lambdaのプローブを利用し、リモート実行用のAWSプロファイルを指定する例があります。

## 実行条件

- READMEにはmacOS、Linux、Windows向けの配布方法が記載されています。Goでインストールする場合はGo 1.27以降が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、インストール後に `updo monitor https://example.com` を実行して監視を開始します。複数URLは `updo monitor https://example.com https://github.com` のように指定できます。間隔やタイムアウトは `--refresh` と `--timeout` で設定でき、TOML設定ファイルは `updo monitor --config <config-file>` で読み込みます。

## 変更履歴

- 2026-12-27: 初回登録
