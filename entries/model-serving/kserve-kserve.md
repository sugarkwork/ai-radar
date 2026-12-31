---
name: "KServe"
genre: "model-serving"
url: "https://github.com/kserve/kserve"
repo: "kserve/kserve"
license: "Apache-2.0"
language: "Go"
created: "2019-03-27"
updated: "2026-12-30"
commit_cadence: "daily"
archived: false
stars: 6362
forks: 1897
open_issues: 442
size_kb: 562481
commits_30d: 95
commits_90d: 100
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138350407323660638"]
fetched_at: "2026-12-31T19:01:25.677477+00:00"
---

# KServe

## 出来ること

- Kubernetes上で生成AI・予測AIの推論をデプロイする基盤。READMEでは、vLLM・llm-dバックエンド、OpenAI互換推論プロトコル、GPU利用、モデルキャッシュ、KVキャッシュのCPU・ディスクへのオフロード、リクエストに基づくオートスケーリングを生成AI向け機能として挙げている。予測AIでは複数フレームワークへの対応、推論コンポーネント間のルーティング、カナリア展開、InferenceGraphによるパイプライン・アンサンブル、scale-to-zero、モデル説明、監視機能を挙げている。

## 目的・背景

- 生成AIと予測AIの推論を単一のプラットフォームで扱い、簡単なデプロイから大規模運用までを支援することを目的としている。

## 依存関係

- Kubernetes上で利用する。READMEは導入方式として標準Kubernetes、Knative、ModelMesh、およびKubeflowへの導入を案内している。

## 実行条件

- Kubernetesが前提。標準Kubernetes導入は軽量だが、カナリア展開とリクエストベースのscale-to-zeroには対応しないとREADMEに記載されている。Knative導入はInferenceServiceのサーバーレスデプロイ向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Quick Installation」からローカルマシンへの導入手順を参照し、「Create your first InferenceService」のガイドに進む。

## 変更履歴

- 2026-12-31: 初回登録
