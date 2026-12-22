---
name: "Tencent WeKnora"
genre: "rag"
url: "https://github.com/Tencent/WeKnora"
repo: "Tencent/WeKnora"
license: "unknown"
stars: 39789
language: "Go"
created: "2025-07-22"
updated: "2026-12-21"
forks: 5713
open_issues: 1666
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 267303
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134273543852773595"]
fetched_at: "2026-12-21T20:36:59.564244+00:00"
---

# Tencent WeKnora

## 出来ること

- 公式READMEによると、WeKnoraは企業文書の理解、意味検索、推論のためのオープンソース知識フレームワーク。同じ知識ベースをRAGでの検索、複数段階タスク向けのエージェント、知識整理用wikiで利用できる。Feishu Wiki/Drive、Confluence、GitLab、Notion、Yuque、DingTalk Docsなどからの自動同期、PDF・Word・画像・Excel・XMindなど10種類以上の形式、WeCom・Feishu・Slack・TelegramなどへのQ&A連携もREADMEに記載されている。これらは公式READMEが説明する機能であり、ここでは独立した実機検証を示さない。

## 目的・背景

- チームの資料が複数の場所に分散し、同じ質問への答えを探しにくいという投稿者の説明に対し、投稿はWeKnoraで文書を集約し、検索・推論・継続更新する構想を紹介している。公式READMEも、チーム文書をまとめて検索・推論し、最新状態に保つ知識フレームワークと説明している。

## 依存関係

- Docker Composeでの起動にはDocker、Docker Compose、Gitが必要とREADMEに記載。LLM、ベクトルデータベース、ストレージバックエンドは差し替え可能と説明されている。

## 実行条件

- READMEのセルフホスト手順は、リポジトリをcloneし、`.env.example`を`.env`へコピーして必要に応じて編集し、Dockerイメージをpullしてから`docker compose up -d`を実行するもの。ローカルOllamaモデルを使う場合は先に`ollama serve`を起動する旨も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/Tencent/WeKnora.git
cd WeKnora
cp .env.example .env    # 必要に応じて編集
docker compose pull
docker compose up -d
```
起動後はREADME記載のオンボーディング案内に従う。README内の接続先URLは入力資料で省略されているため、ここでは補わない。

## 変更履歴

- 2026-12-22: 初回登録
