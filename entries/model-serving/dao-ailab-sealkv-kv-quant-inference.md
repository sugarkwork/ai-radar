---
name: "SealKV"
genre: "model-serving"
url: "https://github.com/Dao-AILab/sealkv-kv-quant-inference"
flags: ["unverified"]
risk_notes: "READMEに記載された精度・スループット結果はリポジトリ作者による報告で、独立実測ではありません。受領したREADME本文はベンチマーク条件の説明途中で途切れており、記載された数値の再現条件は確認できません。ライセンスも取得済み情報から確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "Dao-AILab/sealkv-kv-quant-inference"
stars: 39
forks: 4
open_issues: 1
size_kb: 22339
language: "Python"
created: "2026-12-07"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 16
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2131895229020258446"]
fetched_at: "2026-12-27T06:46:56.144417+00:00"
---

# SealKV

## 出来ること

- KVキャッシュを2〜4ビットで圧縮し、vLLMで推論を提供する実装。READMEでは、圧縮コードをattention計算中にGPUレジスタ内で復元し、展開済みキャッシュをHBMへ書き戻さない方式を説明しています。

## 目的・背景

- LLM推論時のKVキャッシュのメモリ使用量を抑え、GPUあたりに同時処理できるリクエスト数を増やすことを目的としています。精度やスループットに関する数値はREADME上の作者報告です。

## 依存関係

- READMEのNVIDIA向け手順では、H100（sm_90a）、CUDA 12.8、g++-14以下、uv経由で導入するPython 3.12を指定しています。vLLM 0.16のプラグインとして利用すると記載されています。AMD向けはRadeon AI PRO R9700（gfx1201）とROCmを対象としています。

## 実行条件

- READMEではNVIDIA H100（CUDA）とAMD Radeon AI PRO R9700（ROCm）を対象環境として説明しています。NVIDIA向けには環境構築、テスト、Qwen3-8Bのサーブ例が掲載されています。AMD向けの詳細手順はREADMEが参照するROCmガイドにありますが、その資料本文は今回の入力に含まれていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのH100向け例では、環境構築後に `python -m sealkv_vllm.serve --kv sealkv --model Qwen/Qwen3-8B --max-model-len 16384 --max-num-seqs 8 --port 8000` を実行し、localhostの補完APIへリクエストします。モデル取得やセットアップの前提条件はREADME記載のNVIDIA手順を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
