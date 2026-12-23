---
name: "SSE Conductivity Dataset & Pipeline"
genre: "rag"
url: "https://github.com/Iwakirito/sse-conductivity-pipeline"
repo: "Iwakirito/sse-conductivity-pipeline"
stars: 0
forks: 0
open_issues: 0
size_kb: 8262
language: "Python"
created: "2026-10-09"
updated: "2026-10-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/UFCS/status/2135411086748701089"]
fetched_at: "2026-12-23T04:15:26.683844+00:00"
---

# SSE Conductivity Dataset & Pipeline

## 出来ること

- READMEによると、OBELiX、Liverpool Ionics、Shon et al. (2023) のデータを統合し、固体電解質のイオン伝導率測定値をMaterials Projectの識別子に紐付けるデータセットとパイプラインを提供します。README記載の集計は3,106件の測定値、303件のMaterials Projectエントリです。任意のRAGデモもあります。

## 目的・背景

- READMEは、測定値と構造の対応について証拠Tierを設けています。T1は実験CIFとMaterials Project構造の照合、T2は組成と空間群、T3は組成と結晶系、T4は組成のみです。READMEはT4を多形まで特定した構造対応ではなく、組成レベルのリンクとして扱うよう説明しています。

## 依存関係

- README記載のRAGデモには、ローカルOllamaサーバー（llama3.1:8b）とFAISSインデックス（`05_rag/artifacts/`）が必要です。マッチング処理ではMaterials Project APIキーを環境変数`MP_API_KEY`に設定します。環境作成には`environment.yml`を使います。

## 実行条件

- READMEのQuickstartではconda環境を作成して有効化し、Materials Project APIキーを設定してからマッチングを実行します。RAGデモの詳細設定は`05_rag/RAG_CONFIG.md`を参照する手順です。実行環境のOS条件はREADMEに記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`conda env create -f environment.yml && conda activate sse-pipeline`で環境を作成し、`MP_API_KEY`を設定します。続いて`python 03_matching/tools/batch_match.py --csv data/interim/ObelixSGReady.csv --out data/interim/NewObelixResult.csv --matcher-sweep --use-structure-sg`を実行し、出力を統合する場合は`python build_master_dataset.py`を実行します。

## 変更履歴

- 2026-12-23: 初回登録
