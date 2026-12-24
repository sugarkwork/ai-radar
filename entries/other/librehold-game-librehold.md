---
name: "LibreHold"
genre: "other"
url: "https://github.com/librehold-game/librehold"
repo: "librehold-game/librehold"
license: "AGPL-3.0"
stars: 70
language: "Go"
created: "2026-10-28"
updated: "2026-12-13"
forks: 19
open_issues: 7
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 73
size_kb: 10284
archived: false
flags: ["unverified"]
risk_notes: "Alpha版で、更新時にワールドやアカウントがリセットされる場合がある。コードはAGPL-3.0に追加条件があり、アート素材には別ライセンスが適用される。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123355618241122517"]
fetched_at: "2026-12-24T23:33:28.396182+00:00"
---

# LibreHold

## 出来ること

- ブラウザーで遊ぶマルチプレイヤーの村づくり戦略ゲーム。建物や兵種、偵察、支援、戦闘、市場、農場アシスタントがあり、ボットが建設や戦闘を行う。ゲスト参加の短時間ゲーム、招待リンクとQRコードで参加するプライベートワールド、複数日にわたるワールドを用意している。

## 目的・背景

- サーバー上でワールドの状態を維持し、プレイヤーが離れている間も村の成長や軍の移動が続く設計。参加者が少ない場合もボットがマップを埋める。

## 依存関係

- セルフホスト手順ではDocker Composeを使い、Postgresとゲームサーバーのコンテナを起動する。インターネット公開時はHTTPS、夜間バックアップ、Valkeyを共有する設定を含むdeployの手順を参照するよう案内されている。

## 実行条件

- プレイはlibrehold.orgをブラウザーで開く。セルフホストにはDockerが動くamd64またはarm64のマシンが必要。開発環境の要件はNode.js 24以上、Go 1.27以上、Postgres・Valkey用のDocker。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プレイする場合はlibrehold.orgを開いて「Play now」を押す。自分でホストする場合はREADMEのdocker-compose.yml例と.envを用意し、`docker compose up -d`を実行する。ゲームは `http://<server>:8080/` で開く。

## 変更履歴

- 2026-12-24: 初回登録
