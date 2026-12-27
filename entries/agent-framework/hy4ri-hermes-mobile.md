---
name: "Hermes Mobile"
genre: "agent-framework"
url: "https://github.com/Hy4ri/hermes-mobile"
repo: "Hy4ri/hermes-mobile"
license: "Apache-2.0"
stars: 616
language: "Kotlin"
created: "2026-06-15"
updated: "2026-12-26"
forks: 145
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25569
archived: false
flags: ["unverified"]
risk_notes: "cron完了通知は、選択中のprofileでアプリがバックグラウンド接続を維持している間に利用できます。短時間に連続実行された場合は複数の結果が1件の通知にまとまることがあります。READMEはダッシュボードへ外部ネットワークから接続する場合にHTTPSを使うよう案内しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131962346880770110"]
fetched_at: "2026-12-27T07:11:11.514447+00:00"
---

# Hermes Mobile

## 出来ること

- Hermes Agentとのチャット、cronジョブ・skills・plugins・toolsets・モデルやproviderの管理、ライブログの表示、プロセス監視などに使えるAndroidアプリです。通知からの返信にも対応するとREADMEに記載されています。

## 目的・背景

- スマートフォンからHermes Agentに接続して、チャットや管理機能を利用するためのnative Android companion appです。接続先ではHermes dashboardを起動し、スマートフォンから到達できる状態にする必要があります。

## 依存関係

- アプリの接続先としてHermes dashboardが必要です。ソースからdebug APKをビルドする場合、JDK 21以上とAndroid SDKが必要とREADMEに記載されています。

## 実行条件

- README記載のminSdkは26です。接続先dashboardはスマートフォンから到達できるホスト上で起動します。外部ネットワークから接続する場合はHTTPSが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Google Play、F-Droid、ObtainiumまたはGitHubのlatest releaseからアプリを入手します。Hermesホストで `hermes webapp --host 0.0.0.0 --no-open` を実行し、必要に応じてdashboardのログインを設定します。アプリでSign inを選び、dashboardのhostとportを入力してログインします。

## 変更履歴

- 2026-12-27: 初回登録
