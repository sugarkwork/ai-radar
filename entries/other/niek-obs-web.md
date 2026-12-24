---
name: "OBS-web"
genre: "other"
url: "https://github.com/Niek/obs-web"
repo: "Niek/obs-web"
license: "GPL-3.0"
stars: 1513
language: "Svelte"
created: "2020-06-10"
updated: "2026-12-24"
forks: 180
open_issues: 5
commits_30d: 22
commit_cadence: "daily"
commits_90d: 47
size_kb: 4362
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135964183950741629"]
fetched_at: "2026-12-24T14:56:50.888875+00:00"
---

# OBS-web

## 出来ること

- 公式READMEによると、モダンブラウザーからOBSのシーン切替、配信・録画の開始停止、Studio Modeのプレビュー・出力シーン操作、Virtual Camera、Replay Buffer操作ができます。プレビューと出力のライブ表示は1 fpsで更新されます。プロフィールやシーンコレクションの切替、カスタムトランジションにも対応すると記載されています。

## 目的・背景

- OBSを遠隔操作するためのWebアプリです。READMEはデスクトップとモバイルのブラウザーで利用でき、追加インストールは不要と説明しています。

## 依存関係

- OBS v28以降では同梱のobs-websocketを利用します。OBS v27ではobs-websocket v5プラグインの手動インストールが必要です。OBS側でWebSocketサーバーを有効にします。ローカルネットワーク外から操作する場合は、任意でトンネルサービスを設定します。

## 実行条件

- 利用にはモダンブラウザーとOBSが必要です。ソースからビルドする場合はNode.js 22.17以降が必要とREADMEに記載されています。READMEにはDocker起動コマンドも掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWebアプリURL（https://obs-web.niek.tv/）をブラウザーで開き、OBS側で「Tools -> obs-websocket Settings -> Enable WebSocket Server」からWebSocketサーバーを有効にします。外部ネットワークから操作する場合はREADME掲載のトンネル手順を設定します。

## 変更履歴

- 2026-12-24: 初回登録
