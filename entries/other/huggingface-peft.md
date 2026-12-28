---
name: "Hugging Face PEFT"
genre: "other"
url: "https://github.com/huggingface/peft"
repo: "huggingface/peft"
license: "Apache-2.0"
stars: 22079
language: "Python"
created: "2022-11-25"
updated: "2026-12-23"
forks: 2772
open_issues: 149
commits_30d: 35
commit_cadence: "daily"
commits_90d: 100
size_kb: 34836
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137368436707590615"]
fetched_at: "2026-12-28T03:27:19.771363+00:00"
---

# Hugging Face PEFT

## 出来ること

- 事前学習済みモデルの全パラメータではなく、一部の追加パラメータを調整するPEFT手法を提供する。READMEはTransformers、Diffusers、Accelerateとの統合を案内し、LoRAを使った学習準備とアダプターの保存・推論時の読み込み例を掲載している。

## 目的・背景

- READMEによると、大規模な事前学習済みモデルを全体的にファインチューニングする費用が大きいことに対し、調整するパラメータを減らして計算・保存コストを下げることを目的とする。性能やメモリ削減の数値はREADMEに記載された条件下の説明であり、個別環境での再現性は未確認。

## 依存関係

- READMEのQuickstart例ではPyTorch、Transformers、PEFTをimportし、モデルをHugging Face Hubから読み込む。完全な依存関係一覧はこのREADME抜粋から確認できない。

## 実行条件

- READMEは `pip install peft` による導入例を示す。例では `torch.accelerator.current_accelerator()` を使い、利用可能な場合はそのアクセラレーター、そうでなければCUDAを指定している。対応OS、最低バージョン、CPUのみでの条件はこのREADME抜粋に記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`pip install peft` で導入する。Transformersからベースモデルを読み込み、`LoraConfig` を設定して `get_peft_model(model, peft_config)` で包み、学習後に `save_pretrained` で保存する。推論時はベースモデルを読み込み、`PeftModel.from_pretrained` に保存したアダプターを渡す。

## 変更履歴

- 2026-12-28: 初回登録
