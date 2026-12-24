---
name: "NanoQuant"
genre: "model-serving"
url: "https://github.com/SamsungLabs/NanoQuant"
flags: ["unverified"]
risk_notes: "投稿にあるRTX 3050・8GB VRAMでのLlama 2 70B実行、およびperplexity値は添付READMEでは確認できない。READMEの性能・メモリ削減値も著者による主張で、独立実測は未確認。"
repo: "SamsungLabs/NanoQuant"
stars: 134
forks: 14
open_issues: 1
size_kb: 2351
language: "Python"
created: "2026-05-28"
updated: "2026-12-14"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2133797732678770772"]
fetched_at: "2026-12-24T09:14:56.902440+00:00"
---

# NanoQuant

## 出来ること

- 事前学習済みLLMの重みをサブ1ビット水準に量子化するNanoQuantを提供。READMEはOPT、Llama 1/2/3、Qwen 2.5/3、Gemma 2/3、Rnj-1を対応アーキテクチャとして挙げる。

## 目的・背景

- 大規模モデルの重みを強く圧縮し、メモリ使用量と推論速度の改善を目指す研究実装。READMEは最大10倍のメモリ削減、最大3倍のデコード高速化を主張しているが、適用条件や独立検証は添付READMEから確認できない。

## 依存関係

- READMEの導入手順ではPython 3.12のconda環境を作成し、`pip install .`で依存関係を導入した後、`src/nanoquant/kernel`で`bash compile_kernel.sh`を実行してCUDAカーネルをコンパイルする。

## 実行条件

- READMEの例は`python -m nanoquant.main`でモデルを量子化し、校正サンプル数や反復回数、WikiText-2評価タスクを指定する。大規模モデル向けには`--device_map auto`によるGPUとCPUのオフロード例がある。CUDA GEMM/GEMVカーネルを含む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順に、Python 3.12のconda環境を作成・有効化し、リポジトリで`pip install .`、`cd src/nanoquant/kernel`、`bash compile_kernel.sh`を実行する。量子化例はREADMEのBasic Quantizationコマンドを参照。

## 変更履歴

- 2026-12-24: 初回登録
