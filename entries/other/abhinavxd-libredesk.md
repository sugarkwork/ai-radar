---
name: "LibreDesk"
genre: "other"
url: "https://github.com/abhinavxd/libredesk"
flags: ["unverified"]
risk_notes: "有料プランの有無、AIプロバイダーの対応一覧・料金、ベータ指定、引き継ぎ理由の内部メモ、FAQ案の承認処理は添付READMEでは確認できない。実用・再現性は未確認。"
repo: "abhinavxd/libredesk"
stars: 5647
forks: 522
open_issues: 130
size_kb: 15508
language: "Go"
created: "2024-05-12"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/opensourcelab9/status/2134838773531996536"]
fetched_at: "2026-12-21T08:04:03.375753+00:00"
---

# LibreDesk

## 出来ること

- メール・ライブチャット・WhatsAppを共有受信箱で管理する。AIアシスタントはナレッジベースを使ってライブチャットに回答し、必要に応じて担当者へ引き継ぐ。担当者向けAIは返信案の作成、会話の要約、回答の検索を支援する。

## 目的・背景

- 顧客対応を自分の環境で運用し、複数チャネルの問い合わせ管理と担当者の作業を集約する。

## 依存関係

- READMEのRailway構成ではPostgreSQLとRedisを使用する。WhatsApp接続にはMeta Cloud APIを使用する。

## 実行条件

- Docker Compose、Railway、または配布バイナリで導入できる。バイナリ導入ではPostgreSQLの設定とSystemユーザーのパスワード設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDocker手順に従い、docker-compose.ymlとconfig.sample.tomlを取得する。設定ファイルをconfig.tomlにコピーして編集し、docker compose up -dで起動する。docker exec -it libredesk_app ./libredesk --set-system-user-passwordでSystemユーザーのパスワードを設定する。

## 変更履歴

- 2026-12-22: 初回登録
