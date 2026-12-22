---
name: "freebie-radar（资源雷达）"
genre: "other"
url: "https://github.com/ZiChuanLan/freebie-radar"
repo: "ZiChuanLan/freebie-radar"
license: "MIT"
stars: 5944
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-21"
forks: 707
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18306
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文は内蔵データソース63件・既定33件と主張するが、公式READMEは116件・既定67件と記載。 投稿本文は内蔵データソース63件・既定33件と述べるが、公式READMEは116件・既定67件と記載している。実行条件もREADMEのNode.jsバッジ（>=22.5）と能力一覧（node:24-alpine）で表記が異なるため、Docker以外の実行条件は確定できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2122269708309111189"]
fetched_at: "2026-12-21T20:35:12.412370+00:00"
---

# freebie-radar（资源雷达）

## 出来ること

- 公式READMEによると、複数の公開情報源やカスタムRSSから情報を収集し、ルールによる初期選別、AIによる分類、Web画面での閲覧、Telegramへの複数ルート配信を行う自ホスト型の情報集約ツール。READMEは6種の内容形態、28カテゴリ、内蔵116データソース（既定で67件を有効）と説明している。投稿本文の63件・33件という数値とは一致しない。

## 目的・背景

- 投稿者は、無料情報や好条件の情報を手作業で探す際のノイズを減らす用途として紹介し、ブロック語による選別、AI分類、配信先別ルートを説明している。これらの用途・効果の説明は投稿者およびREADMEの記述であり、独立した実測結果ではない。

## 依存関係

- READMEのクイックスタートはDocker Hubの公式イメージを使う。Compose手順ではGitとDocker Composeを使い、`.env`に管理トークン、プロキシ、Telegram設定などを入力する。READMEはデータベースにnode:sqliteを使用し外部データベース不要と説明している。Telegram配信にはPUSH_CHANNELとTelegramのBot Token・Chat IDが必要とされる。

## 実行条件

- 公式README記載のDocker起動例はポート8788を公開し、`$PWD/data`を`/data`にマウントして、`TZ`と`ADMIN_TOKEN`を設定する。README内のNode.js条件はバッジに「>=22.5」、能力一覧に「node:24-alpine」とあり表記が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に従い、`docker run -d --name radar --restart unless-stopped -p 127.0.0.1:8788:8788 -v "$PWD/data:/data" -e TZ=Asia/Shanghai -e ADMIN_TOKEN=自分で設定した24文字のランダム文字列 zichuanlan/freebie-radar:latest`を実行する。Composeの場合は公式リポジトリをcloneし、`.env.example`を`.env`にコピーして必要な値を設定した後、`docker compose pull && docker compose up -d`を実行する。動作確認や実用性は独立検証していない。

## 変更履歴

- 2026-12-22: 初回登録
