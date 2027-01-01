---
name: "pi-peer"
genre: "coding-agent"
url: "https://github.com/shift-labs-ai/pi-peer"
repo: "shift-labs-ai/pi-peer"
license: "MIT"
stars: 128
language: "TypeScript"
created: "2026-08-07"
updated: "2026-08-09"
forks: 10
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 111
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137806041278492698"]
fetched_at: "2027-01-01T08:29:16.567391+00:00"
---

# pi-peer

## 出来ること

- Piセッション間で、相手の一覧表示と名前指定のテキスト送信ができます。ローカルでは同じファイルシステムを共有するセッション間で利用でき、共有Redisを設定すると別マシンのセッションにも送れます。停止中のセッション宛てのメッセージは保存され、再開時に読まれます。メッセージは最大32 KBのプレーンテキストです。

## 目的・背景

- 複数のPiセッション間で、ブランチ更新やテスト状況などを人が端末間で転記する手間を減らすことを目的としています。READMEでは、会話履歴やファイルを送らず、テキストだけに制限する設計と説明しています。

## 依存関係

- リモート利用には共有Redisサーバーが必要です。`ioredis`はリモート機能を有効にした場合に読み込まれ、pi-peerの隣にインストールする必要があるとREADMEに記載されています。

## 実行条件

- Pi拡張としてインストールして使います。ローカル利用はセッション間で同じファイルシステムを参照できることが条件です。リモート利用では各マシンから共有Redisへ接続できるよう設定します。READMEに対応OSやPiの最低バージョンは記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi内で `pi install npm:@shift-labs/pi-peer` を実行します。ローカル利用は追加設定なしで各セッションの起動時に登録されます。リモート利用ではPi内で `/peer-remote` を開いて設定するか、`PI_PEER_REMOTE=redis` と `PI_PEER_REDIS_URL` などの環境変数を設定します。`/peers` でセッション一覧を表示できます。

## 変更履歴

- 2027-01-01: 初回登録
