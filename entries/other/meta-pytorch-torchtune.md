---
name: "torchtune"
genre: "other"
url: "https://github.com/meta-pytorch/torchtune"
repo: "meta-pytorch/torchtune"
license: "BSD-3-Clause"
stars: 5845
language: "Python"
created: "2023-10-20"
updated: "2026-11-19"
forks: 790
open_issues: 492
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 65376
archived: false
flags: ["unverified"]
risk_notes: "公式READMEはtorchtuneの開発が2025年に縮小し、現在は積極的に保守されていないと記載。依存関係と実行環境の詳細は、提供されたREADME本文の範囲では確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137368436707590615"]
fetched_at: "2026-12-28T03:27:07.166754+00:00"
---

# torchtune

## 出来ること

- LLMのpost-trainingや実験向けPyTorchライブラリ。READMEにはSFT、知識蒸留、DPO、PPO、GRPO、量子化対応学習のレシピ、モデル実装、学習・評価・量子化・推論向けYAML設定が記載されている。

## 目的・背景

- LLMのauthoring、post-training、実験を行うためのライブラリとしてREADMEで紹介されている。READMEは開発が2025年に縮小し、積極的な保守は終了したと案内している。

## 依存関係

- 提供されたREADME本文の範囲では、依存パッケージの詳細を確認できない。

## 実行条件

- READMEには単一デバイス、複数デバイス、複数ノードのレシピ例がある。必要なハードウェア、OS、PythonやPyTorchのバージョンなどの詳細は提供された本文の範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`tune run lora_finetune_single_device --config llama3_2/3B_lora_single_device` を実行する。利用可能な設定の一覧は `tune ls lora_finetune_single_device` で確認する例が示されている。

## 変更履歴

- 2026-12-28: 初回登録
