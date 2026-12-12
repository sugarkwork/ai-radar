---
name: "MACaQ"
genre: "model-serving"
url: "https://github.com/huawei-csl/MACaQ"
repo: "huawei-csl/MACaQ"
license: "Apache-2.0"
stars: 443
language: "C++"
created: "2026-11-10"
updated: "2026-12-12"
forks: 30
open_issues: 8
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 31
size_kb: 17367
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/ai_hakase_/status/2121393437375181031"]
fetched_at: "2026-12-12T21:22:39.701724+00:00"
---

# MACaQ

## 出来ること

- 公式READMEでは、Diffusers、llama.cpp、vLLM、PyTorch向けに、テキスト・画像・動画・音声モデルを量子化して実行するプロジェクトと説明されています。MACaQ-Rでは既存の量子化GGUFを元モデル等に基づいて精錬し、標準 llama.cpp で実行できる形式を保つとしています。性能や品質に関する数値はREADME掲載のプロジェクト側の報告です。

## 目的・背景

- モデルやバックエンドに応じた低精度量子化を行い、ローカル推論やサービングに使うことを目的とするプロジェクトです。READMEは、量子化時間や品質に関する比較結果も提示していますが、ここではプロジェクト側の説明として扱います。

## 依存関係

- READMEはPython 3.12を案内し、バックエンドごとに別の環境を使うよう記載しています。個別バックエンドの追加依存関係や対応バージョンは、それぞれのガイドに記載されています。

## 実行条件

- README記載のバックエンドはDiffusers、llama.cpp、vLLM、PyTorchです。llama.cppはCPU実行にも対応するとREADMEにあります。MACaQ-Rの例では、量子化済みGGUF、対応する元モデル、teacher GGUF、キャリブレーションデータを指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMACaQ-R例では、リポジトリのPython環境から `llamacpp/macaq.py refine` を実行し、`--model`、`--hf`、`--teacher`、`--calibration`、`--output`、`--work-dir` を指定してGGUFを作成します。生成したファイルは `llama cli -m models/model-macaq-r.gguf` で実行する例が示されています。セットアップとモデル別レシピはREADMEからリンクされた llama.cpp ガイドを参照してください。

## 変更履歴

- 2026-12-12: 初回登録
