---
name: "Glance"
genre: "other"
url: "https://github.com/glanceapp/glance"
repo: "glanceapp/glance"
stars: 38797
forks: 1584
open_issues: 359
size_kb: 20659
language: "Go"
created: "2024-04-27"
updated: "2026-12-23"
archived: false
license: "AGPL-3.0"
commits_30d: 53
commits_90d: 86
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136138079618408911"]
fetched_at: "2026-12-25T05:20:17.910947+00:00"
---

# Glance

## 出来ること

- RSS、Reddit、Hacker News、天気、YouTube、Twitch、金融市場価格、Dockerコンテナの状態、サーバー統計などをウィジェットとして表示する。ページや列の配置、テーマ、CSSを設定できる。

## 目的・背景

- 複数の情報源を自分用のダッシュボードにまとめるセルフホスト向けソフトウェア。READMEは軽量性を特徴として挙げている。読み込み速度は通信速度やウィジェット数に依存すると説明している。

## 依存関係

- 推奨の導入方法はDocker Compose。コンテナを使わず、配布済みバイナリとYAML設定ファイルを使用する方法も記載されている。

## 実行条件

- READMEではLinux、Windows、macOS向けのコンパイル済みバイナリを案内している。手動実行時は配置先のglance.ymlを読み込み、別の場所を指定する場合は --config を使う。手動Compose例ではホストのconfigディレクトリを /app/config にマウントし、8080番ポートを公開する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker Compose用テンプレートを取得し、docker-compose.yml、config/home.yml、config/glance.yml を必要に応じて編集する。docker compose up -d で起動し、問題があれば docker compose logs でログを確認する。

## 変更履歴

- 2026-12-25: 初回登録
