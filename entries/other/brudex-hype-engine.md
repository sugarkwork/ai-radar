---
name: "Hype Engine"
genre: "other"
url: "https://github.com/brudex/hype-engine"
repo: "brudex/hype-engine"
license: "AGPL-3.0"
stars: 7
language: "JavaScript"
created: "2026-01-24"
updated: "2026-10-24"
forks: 1
open_issues: 27
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6947
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとv0.1.0の初期公開版で、ビジュアルワークフロービルダーと追加プロバイダー対応は開発中。README記載の対応先はFacebook、Instagram、LinkedIn、X/Twitter。TikTokはロードマップ上で、現時点の対応とは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:36:10.795464+00:00"
---

# Hype Engine

## 出来ること

- READMEでは、複数プロジェクトのソーシャルアカウント管理、投稿の下書き・予約・定期投稿、投稿履歴、メディアライブラリ、タグ、カレンダー、投稿データのレポートとAPIを案内している。Facebook、Instagram、LinkedIn、X/Twitterへの投稿に対応すると記載。外部自動化向けのプロジェクト単位APIと、トリガー・ロジック・AI・HTTP・投稿ノードを持つドラッグ＆ドロップ式ビジュアルフロービルダーも説明されているが、後者は開発中。

## 目的・背景

- READMEによると、投稿管理ツールの使いやすさ、機能、費用に関する課題をきっかけに、データとインフラの管理権を保てる無料のセルフホスト型ソーシャル投稿自動化ツールとして開発された。

## 依存関係

- READMEのQuick startではDocker DesktopまたはDocker EngineとCompose v2が必要。

## 実行条件

- README記載のDocker起動手順は、`.env.example`を`.env`へコピーし、`DBPASS`と`JWT_SECRET`のプレースホルダー値を置き換えてから`docker compose up --build`を実行する。起動後はブラウザーでローカルのアプリを開く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Docker DesktopまたはDocker EngineとCompose v2を用意する。
2. `cp .env.example .env`を実行する。
3. `.env`内の`DBPASS`と`JWT_SECRET`を置き換える。
4. `docker compose up --build`を実行する。
5. READMEに示されたローカルURLを開く。

## 変更履歴

- 2026-12-27: 初回登録
