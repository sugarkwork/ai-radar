---
name: "LoopRes"
genre: "other"
url: "https://github.com/NUS-HPC-AI-Lab/LoopRes"
repo: "NUS-HPC-AI-Lab/LoopRes"
license: "MIT"
stars: 137
language: "Python"
created: "2026-11-23"
updated: "2026-12-20"
forks: 14
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 8
size_kb: 885
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能向上は著者の報告であり、独立実測ではありません。READMEだけでは実用時の再現性や実行環境ごとの性能を確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125549261488320986"]
fetched_at: "2026-12-28T19:45:43.209677+00:00"
---

# LoopRes

## 出来ること

- 事前学習済みLLMをファインチューニングしてループ型Transformerに変換する実装です。各ループの出力に学習可能なloop-aware keyを持たせ、各層が直近Wループの出力を読む方式を説明しています。READMEは、Qwen3-1.7Bで計算量2倍時にSFT比29.1%向上したこと、6モデル・3系統・最大30Bでの評価などを報告しています。これらはREADME上の著者報告です。

## 目的・背景

- 事前学習済みLLMの層を複数回ループさせることで、推論時の計算量を活用する研究実装です。ループ間の残差接続に学習済みキーを用い、直近のループ出力に読む範囲を制限する方法を示しています。

## 依存関係

- README記載の環境はPython 3.11、transformers 5.2、torch 2.10で、インストール後にflash-attnを追加します。評価には別途Apptainer 1.5.4が案内されています。

## 実行条件

- READMEの学習例はtorchrunで4 GPUを使用し、global batch size 16のpacked samples設定です。推論例はCUDAを指定しています。記載されたGPU以外の構成での要件や動作はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`conda create -n loopres python=3.11 -y`で環境を作り、`pip install -e .`と`pip install flash-attn`を実行します。データを`python -m scripts.download_data --subsets Qwen3-235B-A22B --output data/LoopRes-Qwen3-SFT`で取得し、`python -m scripts.prepare_data --source data/LoopRes-Qwen3-SFT/Qwen3-235B-A22B --output data/Qwen3-235B-A22B-16k --max-length 16384`で準備します。学習は`torchrun --nproc_per_node 4 -m scripts.train --config configs/loopres.yaml`、推論はモデルを取得後に`python -m scripts.infer --checkpoint checkpoints/LoopRes-Qwen3-1.7B --prompt "Give me a short introduction to large language model." --max-new-tokens 32768 --device cuda`で実行する例です。

## 変更履歴

- 2026-12-28: 初回登録
