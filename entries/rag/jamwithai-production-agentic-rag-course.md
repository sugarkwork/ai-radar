---
name: "Production Agentic RAG Course"
genre: "rag"
url: "https://github.com/jamwithai/production-agentic-rag-course"
repo: "jamwithai/production-agentic-rag-course"
license: "MIT"
stars: 11313
language: "Python"
created: "2025-08-06"
updated: "2026-06-05"
forks: 2419
open_issues: 33
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10357
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順には旧リポジトリ名 arxiv-paper-curator が残る。実機での動作・再現性は未確認。直近90日間のコミットは0件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134563453654180212"]
fetched_at: "2026-12-21T06:58:01.415621+00:00"
---

# Production Agentic RAG Course

## 出来ること

- arXiv論文の取得・解析から、BM25検索、ハイブリッド検索、ローカルLLMによる回答生成までを段階的に学ぶ。第6週はLangfuseとRedis、第7週はLangGraphとTelegram Botを扱う。

## 目的・背景

- キーワード検索の基礎を学び、その後にベクトル検索を組み合わせる構成。READMEは研究論文を扱うRAGシステムの実装学習を目的としている。

## 依存関係

- Docker Compose、Python 3.12+、uv。構成要素はFastAPI、PostgreSQL、OpenSearch、Airflow、Ollama。後半ではGradio、Langfuse、Redis、LangGraph、Telegram Botを扱う。

## 実行条件

- READMEの要件はDocker Desktop、Python 3.12+、uv、メモリ8GB以上、空きディスク20GB以上。Jina embeddingsとLangfuseのキーを.envに設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象リポジトリをcloneして移動する。
2. `cp .env.example .env` で設定ファイルを作り、キーを設定する。
3. `uv sync` を実行する。
4. `docker compose up --build -d` で起動する。
5. READMEの週別リリースを参照して学習する。

## 変更履歴

- 2026-12-22: 初回登録
