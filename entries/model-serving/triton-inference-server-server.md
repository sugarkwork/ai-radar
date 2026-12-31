---
name: "NVIDIA Triton Inference Server"
genre: "model-serving"
url: "https://github.com/triton-inference-server/server"
repo: "triton-inference-server/server"
license: "BSD-3-Clause"
stars: 11228
language: "Python"
created: "2018-10-04"
updated: "2026-12-24"
forks: 1889
open_issues: 884
commits_30d: 30
commit_cadence: "daily"
commits_90d: 80
size_kb: 41168
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138350407323660638"]
fetched_at: "2026-12-31T18:59:27.369603+00:00"
---

# NVIDIA Triton Inference Server

## 出来ること

- Triton Inference Serverは、複数の機械学習・深層学習フレームワークのモデルを配信するサーバー。READMEでは、同時実行、動的・シーケンスバッチ処理、モデルアンサンブル、HTTP/REST・gRPC推論プロトコル、GPU利用率・スループット・レイテンシ等のメトリクスを機能として挙げている。これらはREADMEの説明であり、ここでは独立実測していない。

## 目的・背景

- READMEは、クラウド、データセンター、エッジ、組み込み環境での推論配信に使うオープンソースソフトウェアとして説明している。

## 依存関係

- READMEの3ステップ例はDockerとNGC Tritonコンテナを使う。推奨ビルド・利用方法もDockerイメージとされている。コンテナを使わないインストール方法もドキュメントとして案内されている。

## 実行条件

- READMEはNVIDIA GPU、x86・ARM CPU、AWS Inferentiaを対応先として記載し、CPUのみの実行例も案内している。具体的な要件はモデルや構成に応じた公式ドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、(1) r26.12ブランチをcloneしてdocs/examplesのfetch_models.shを実行、(2) NGC TritonコンテナをGPU付きで起動してdensenet_onnxをロード、(3) 別のSDKコンテナからimage_clientで推論要求を送る。READMEにはCOFFEE MUGなどの分類結果例が掲載されている。

## 変更履歴

- 2026-12-31: 初回登録
