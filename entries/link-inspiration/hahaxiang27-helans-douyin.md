---
name: "Helans AI · 抖音 AI 短视频获客与带货"
genre: "link-inspiration"
url: "https://github.com/hahaxiang27/helans-douyin"
repo: "hahaxiang27/helans-douyin"
license: "MIT"
stars: 59
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-21"
forks: 10
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 8597
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135181936188600368"]
fetched_at: "2026-12-22T04:13:06.546683+00:00"
---

# Helans AI · 抖音 AI 短视频获客与带货

## 出来ること

- 公式READMEによると、同梱の精选库から抖音事例を業界・形式・再生数・いいね数・投稿日で絞り込み、リンクや共有文を入力して作品を保存し、商品・対象客層・転換目標をもとに改編指令を作成できます。改編指令のコピーは動画ファイルを生成しません。README記載の2026-12-21公開スナップショットは91事例、17業界、31形式です。

## 目的・背景

- 同業者の動画事例を探して保存し、自身の商品や目標に合わせた創作指令を作る作業台として説明されています。READMEは、再生数やいいね数は実際の売上を示さず、AIラベルも生成方法を逐フレームで確認したものではないとしています。

## 依存関係

- Docker Composeで起動する場合はGitとCompose対応Dockerが必要です。Python起動の場合、READMEはPython 3.9以降・追加のPythonパッケージ不要と記載しています。開発・テスト環境についてはNode.js 22以降、Python 3.9以降、Playwrightを挙げています。

## 実行条件

- README記載の標準起動は `git clone https://github.com/hahaxiang27/helans-douyin.git`、`cd helans-douyin`、`docker compose up -d --build` です。標準ポートでローカルアクセスできます。ポート変更時はプロジェクト直下の `.env` に `HELANS_PORT=8787` を設定します。Pythonでは `python3 server.py` でも起動できます。閲覧、既存事例の絞り込み・保存、CSV出力、改編指令のコピーにはキー不要と説明されています。新規キーワード検索と新規リンク取込にはMonidキーが必要で、上級の原帖解析・プレビューには任意のpopostキーを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitとCompose対応Dockerを用意し、公式リポジトリをcloneします。2. リポジトリ内で `docker compose up -d --build` を実行します。3. README記載のローカルURLを開きます。4. 業界や形式で事例を絞り込み、必要ならリンクまたは共有文を入力して保存します。5. 「复刻同款」または「链接复刻」で商品・対象客層・転換目標を入力し、生成された指令を自身の創作ツールへコピーします。新規検索・取込は外部APIの費用が発生し得るため、実行前に費用を確認するようREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
