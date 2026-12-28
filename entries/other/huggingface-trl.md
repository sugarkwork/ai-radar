---
name: "TRL"
genre: "other"
url: "https://github.com/huggingface/trl"
repo: "huggingface/trl"
license: "Apache-2.0"
stars: 20108
language: "Python"
created: "2020-03-27"
updated: "2026-12-27"
forks: 3242
open_issues: 282
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 58217
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137368436707590615"]
fetched_at: "2026-12-28T03:27:52.058341+00:00"
---

# TRL

## 出来ること

- 基盤モデルの事後学習に使うPythonライブラリ。READMEではSFT、GRPO、DPO、KTO、報酬モデル学習などのTrainerと、SFT・DPO・KTO向けCLIを案内している。Transformers上で動作し、DDP、DeepSpeed ZeRO、FSDPなどの分散学習をサポートすると説明されている。

## 目的・背景

- 既存の基盤モデルをカスタムデータセットで事後学習するためのライブラリ。READMEは、TrainerがTransformers Trainerのラッパーであり、PEFTによるLoRA/QLoRAや量子化を通じて大規模モデルを比較的控えめなハードウェアで学習できると説明している。実際の性能・必要資源はモデル、設定、ハードウェアに依存し、この資料だけでは確認していない。

## 依存関係

- READMEに記載された基盤は🤗 Transformers。分散実行には🤗 Accelerateと、構成に応じてDDP、DeepSpeedまたはFSDPを利用する。PEFT連携、Unsloth連携も記載。AsyncGRPOTrainerではvLLMとkernelsが必要で、accuracy_reward利用時はmath-verifyも必要。

## 実行条件

- READMEはPythonパッケージを `pip install trl` で導入する方法を示す。GPU、OS、Pythonの対応バージョンや必要VRAMの具体的条件は、添付READMEの記載範囲では確認できない。AsyncGRPOの例では生成用GPU 0と学習用GPU 1を使い、vLLMサーバーを起動してから学習スクリプトを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSFT例に沿う場合、`trl` をインストールし、`datasets.load_dataset` でデータセットを読み込み、`SFTTrainer(model="Qwen/Qwen2.5-0.5B", train_dataset=dataset)` を作成して `trainer.train()` を呼ぶ。これはREADME掲載の例であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-28: 初回登録
