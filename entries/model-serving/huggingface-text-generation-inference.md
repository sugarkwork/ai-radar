---
name: "Text Generation Inference (TGI)"
genre: "model-serving"
url: "https://github.com/huggingface/text-generation-inference"
repo: "huggingface/text-generation-inference"
license: "Apache-2.0"
stars: 10861
language: "Python"
created: "2022-10-08"
updated: "2026-03-21"
forks: 1293
open_issues: 324
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14170
archived: true
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 候補投稿はTGIをAIシステムの監視・評価・改善に役立つプロジェクト群の一つとして並べているが、READMEはLLMのテキスト生成を配信するツールキットと説明している。監視・評価ツールとしての位置付けはREADMEで確認できない。 READMEによると現在はメンテナンスモードで、今後受け付けるのは軽微なバグ修正、ドキュメント改善、軽量な保守作業。CPU実行は意図された環境ではなく、性能が低い可能性がある。機能・性能の記述はREADMEに基づき、独立した実機検証ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137040022314324077"]
fetched_at: "2026-12-28T01:17:56.359499+00:00"
---

# Text Generation Inference (TGI)

## 出来ること

- オープンソースの大規模言語モデルを配信するサーバー。READMEにはトークンのストリーミング、継続的バッチ処理、複数GPUでのTensor Parallelism、量子化、Safetensors読み込み、JSON形式の出力指定などが記載されている。READMEはプロジェクトがメンテナンスモードに入ったと案内している。

## 目的・背景

- LLMのテキスト生成をデプロイ・提供するためのツールキット。READMEによればHugging FaceのHugging Chat、Inference API、Inference Endpointsで使用されている。

## 依存関係

- 公式Dockerコンテナを使う方法がREADMEに掲載されている。NVIDIA GPUを使う場合はNVIDIA Container Toolkitが必要で、CUDA 12.2以降のドライバーを推奨。モデルの重みを取得して実行する。

## 実行条件

- READMEの例はDockerで公式イメージを起動し、GPUを利用する構成。NVIDIA GPUのほか、AMD Instinct MI210/MI250向けのROCm起動例も記載。GPUやCUDAなしでも起動可能だが、`--disable-custom-kernels`を付ける必要があり、CPUは想定プラットフォームではなく性能が低い可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例では、`model=HuggingFaceH4/zephyr-7b-beta`を指定し、公式Dockerイメージ`ghcr.io/huggingface/text-generation-inference:3.3.5`をポート8080で起動する。その後、`POST http://127.0.0.1:8080/generate_stream`にJSON形式の`inputs`と`parameters`を送って生成を要求する。NVIDIA GPUの場合は事前にNVIDIA Container Toolkitを用意する。

## 変更履歴

- 2026-12-28: 初回登録
