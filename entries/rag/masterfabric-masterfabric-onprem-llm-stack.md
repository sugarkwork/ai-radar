---
name: "MasterFabric · On-Prem LLM Stack"
genre: "rag"
url: "https://github.com/masterfabric/masterfabric-onprem-llm-stack"
flags: ["unverified"]
risk_notes: "READMEに記載された測定値はApple M4 Pro上のDocker/Colima、k3d環境で得た結果で、CPU推論。別環境での再現性は未確認。README上でライセンスが明示されているかは、提供されたREADME本文の範囲では確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "masterfabric/masterfabric-onprem-llm-stack"
stars: 0
forks: 0
open_issues: 0
size_kb: 2561
language: "Python"
created: "2026-11-21"
updated: "2026-11-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 68
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:15:57.856076+00:00"
---

# MasterFabric · On-Prem LLM Stack

## 出来ること

- READMEによると、ローカルKubernetes上でオープンウェイトのチャットモデルと埋め込みモデルをOpenAI互換APIとして提供し、pgvectorの文書コーパスを検索するRAG APIを構成する。入力・検索コンテキスト・出力へのガードレール、リクエストごとのクロスエンコーダ再ランキング、PrometheusとGrafanaによる監視を含む。READMEには検索品質、回答品質、ガードレール、再ランキング、負荷の測定結果も掲載されている。

## 目的・背景

- ラップトップ規模のローカルKubernetes環境で、モデル提供、RAG、ガードレール、監視をHelm chartにまとめたオンプレミスLLM基盤を示す。READMEはCPU推論で測定した環境と制約を記載している。

## 依存関係

- README記載の構成要素は、k3d/k3s、Traefik、llama.cpp（vLLMへの切り替え विकल्पも記載）、Qwen2.5-1.5B-Instruct、bge-small-en-v1.5、Granite Guardian 3.2、bge-reranker-v2-m3、PostgreSQL 16とpgvector、FastAPI、Prometheus、Grafana。

## 実行条件

- READMEにある測定環境はApple M4 Pro、Docker経由のColima（6 vCPU、10 GB）、k3d（k3s v1.31.6）。Docker VMからGPUにアクセスできないため推論はCPUで実行したと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文にはQuickstartへの目次リンクがあるが、手順本文は入力範囲に含まれていないため、実行コマンドや手順は確認できない。

## 変更履歴

- 2026-12-26: 初回登録
