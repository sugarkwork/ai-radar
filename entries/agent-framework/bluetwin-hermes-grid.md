---
name: "Hermes Grid"
genre: "agent-framework"
url: "https://github.com/bluetwin/hermes-grid"
repo: "bluetwin/hermes-grid"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 397
archived: false
flags: ["unverified"]
risk_notes: "機能・手順は公式READMEの記載に基づき、実用性と再現性は独立確認していない。READMEはHermesのインストールとカンバンボードを前提としている。LANモードにはログインがなく、同一マシンまたはプライベートネットワークからのGETアクセスを許すと記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2133049553909629281"]
fetched_at: "2026-12-26T07:03:56.160582+00:00"
---

# Hermes Grid

## 出来ること

- Hermesの各エージェントとカンバンボードを3D都市として表示する。カードは進行に応じて塔になり、エージェントは担当カードへ移動する。ブロック中のカード、レビュー待ちやマージ待ち、PRのCI状態を視覚表示し、要対応・ブロック状況・滞留時間・トークン使用量のパネルを表示するとREADMEに記載。直近24時間または7日間を90秒で再生し、1日分を20秒の動画にレンダリングできるとの説明もある。

## 目的・背景

- Hermesのエージェントとボード上の作業を、3D都市の画面で把握するためのプラグイン。READMEによると読み取り専用で、データベースを読み取り専用モードで開き、名前・件数・状態・タイムスタンプのみを読み、メッセージ、コメント、ファイル本文は読まない。ツール、フック、定期タスクは登録しない。

## 依存関係

- Hermesのインストールとカンバンボードが必要。CI状態表示には任意でghコマンドが必要。動画出力にはNode、Chrome、ffmpegが必要とREADMEに記載。プラグイン配布フォルダーにはビルド済み画面が含まれ、Python依存はない。

## 実行条件

- Hermesプラグインとして `hermes plugins install bluetwin/hermes-grid/hermes-grid`、続けて `hermes plugins enable hermes-grid` を実行し、Hermes gatewayを再起動するかアプリでプラグインを再スキャンして「Grid」ページを開く。単体ページは `npm install` の後に `python3 server.py` で起動する。既定ではloopbackで待ち受ける。LANモードは `server.py 9130 --lan` または `HERMES_GRID_LAN=1` で有効化できるがログインはなく、READMEはインターネットへ公開しないよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermesとカンバンボードを用意する。2. `hermes plugins install bluetwin/hermes-grid/hermes-grid` を実行する。3. `hermes plugins enable hermes-grid` を実行する。4. Hermes gatewayを再起動するかアプリでプラグインを再スキャンし、「Grid」ページを開く。追加設定なしで動作するとREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録
