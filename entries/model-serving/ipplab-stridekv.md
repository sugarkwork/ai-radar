---
name: "StrideKV"
genre: "model-serving"
url: "https://github.com/iPPLab/StrideKV"
repo: "iPPLab/StrideKV"
stars: 22
forks: 2
open_issues: 0
size_kb: 519
language: "Python"
created: "2026-12-17"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2136263158927147054"]
fetched_at: "2026-12-25T05:15:53.644253+00:00"
---

# StrideKV

## 出来ること

- StrideKVは長文LLMのバッチ推論で、CPUに保持した過去のKVキャッシュの検索とGPU転送を一定の間隔で実行する。検索しないステップではGPU上の取得済みKVを再利用し、新しいKVを追加する。既定の間隔は2ステップ。作者の測定では、A100 80GB、Llama-3-8B-1M、60Kコンテキスト、バッチ48でShadowKVの378.33 tok/sに対しStrideKVは627.88 tok/s（約66%増）だった。独立測定は未実施。128K RULERの4モデル平均精度はShadowKV比で0.60ポイント低下したと報告されている。

## 目的・背景

- 長文推論では過去のKVの選択とCPUからGPUへの転送が遅延要因となる。StrideKVはバッチ内の全リクエストで検索タイミングを同期させ、検索しないステップの転送を省く方式を採用する。検索間隔による精度と速度の変化はモデルや評価条件に依存する。

## 依存関係

- READMEの試験環境はPython 3.10、PyTorch 2.3.1、CUDA 12.1以上。ネイティブCUDA拡張はCUTLASS、FlashInfer、RAFT、pybind11の固定されたサブモジュールに依存する。

## 実行条件

- 作者の試験GPUはNVIDIA A100 80GB（SM80）。モデル登録にはLlama-3-8B-Instruct-Gradient-1048k、GLM-4-9B-Chat-1M、Meta-Llama-3.1-8B-Instruct、Qwen2-7B-Instructがある。ローカルの重みは--model-pathまたはweights/で指定できる。検索間隔は--sまたは--stride-sで設定する。Qwen2は4倍のYaRNによる128K拡張を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の取得・環境作成手順は以下。
```bash
git clone --recursive https://github.com/iPPLab/StrideKV.git
cd StrideKV
# 再帰取得していない場合
git submodule update --init
conda create -n stridekv python=3.10 -y
```
添付READMEはこの直後で途切れており、依存関係のインストールと推論実行の完全なコマンドは確認できない。

## 変更履歴

- 2026-12-25: 初回登録
