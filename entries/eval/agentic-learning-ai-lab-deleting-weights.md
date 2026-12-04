---
name: "Deletion Tuning: LLM post-training by deleting weights"
genre: "eval"
url: "https://github.com/agentic-learning-ai-lab/deleting-weights"
repo: "agentic-learning-ai-lab/deleting-weights"
license: "MIT"
stars: 140
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
forks: 12
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 7947
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2120427139329556891"]
fetched_at: "2026-12-02T05:26:29.306253+00:00"
---

# Deletion Tuning: LLM post-training by deleting weights

## 出来ること

- GRPO、教師ありファインチューニング（SFT）、オンポリシー自己蒸留（SDFT）でDeletion Tuningを学習し、学習したマスクを保存・評価できます。マスクをベースモデルへ適用し、TransformersまたはvLLMで読み込める標準モデルとして保存する手順も示されています。READMEは論文の報告として、三つの事後学習設定で、重みの0.05%未満をゼロ化する方法が全重みファインチューニングに匹敵したと述べています。これはREADMEに記載された論文の主張であり、この候補で独立に再測定した結果ではありません。

## 目的・背景

- 事前学習済みLLMが新しい能力を得るために、どれだけの重みを変更する必要があるかを調べる研究の公式コードです。READMEは、学習済みマスクが対応する全重みファインチューニングのチェックポイントより数百から数千倍小さく、継続学習時の忘却を抑えるという論文の主張を紹介しています。

## 依存関係

- 学習設定ごとに別の環境を作成します。README記載の例ではGRPOはPython 3.10、PyTorch 2.8.0、CUDA 12.6向けパッケージ、FlashAttention 2.8.3、vLLM 0.11.0、SFTはPython 3.10とPyTorch 2.7.1、SDFTはPython 3.12を使用します。各設定のrequirementsファイルもインストールします。

## 実行条件

- Linux用のCUDA関連wheelを使うGRPOセットアップ例がREADMEにあります。学習・評価では、指定されたモデル、データセット、各設定の環境が必要です。GRPOはGSM8KまたはSimpleRL-Zoo、SFTはMMLU-ProまたはBBEH、SDFTはToolAlpacaまたはScienceを扱う手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GRPOの例では、READMEのSetup手順に従って環境を用意し、`bash scripts/prepare_grpo_data.sh`でデータを準備した後、`bash scripts/train_grpo.sh llama1b outputs/grpo/llama1b`で学習します。学習済みマスクは`bash scripts/evaluate_grpo.sh llama1b outputs/grpo/llama1b/global_step_125/mask outputs/eval/llama1b`のように評価できます。マスクを配布先から取得するコマンドと、ベースモデルへ適用するコマンドもREADMEにあります。

## 変更履歴

- 2026-12-04: 初回登録
