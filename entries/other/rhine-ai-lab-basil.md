---
name: "Basil-1B"
genre: "other"
url: "https://github.com/Rhine-AI-Lab/basil"
repo: "Rhine-AI-Lab/basil"
license: "unknown"
stars: 56
language: "Python"
created: "2026-12-08"
updated: "2026-12-30"
forks: 5
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 2554
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADMEに記載された作者報告で、独立した再測定は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137683877279985678"]
fetched_at: "2027-01-01T17:40:33.822997+00:00"
---

# Basil-1B

## 出来ること

- Basil-1Bの推論、事前学習、教師ありファインチューニング、強化学習などの事後学習、モデルマージ、Temporal Self-Distillationを扱うコードを提供。READMEは数学・コード向けの1Bパラメータ拡散言語モデルと説明している。

## 目的・背景

- READMEによると、Basil-1BはUniversity of BaselのRhine AI Labがゼロから学習したモデル。学習データ量やベンチマーク結果などの数値はリポジトリ作者の報告。

## 依存関係

- 既定の `uv sync` は推論用のPyTorch、Triton、safetensors、tokenizers、huggingface-hubを導入する。学習用は `uv sync --extra train`、RL・事後学習用は `uv sync --extra rl` の追加指定がREADMEに記載されている。

## 実行条件

- 推論実装はTritonとCUDA Graphを使うとREADMEに記載。H200はREADMEの性能測定条件として明示されているが、最低GPU要件や対応OSの説明は提示されたREADME本文では確認できない。Hugging Face Transformers経由の例は `trust_remote_code=True` を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、推論用途なら `uv sync` を実行する。READMEにはチェックポイントを指定する `basil-infer` CLIと、`transformers` の `AutoModelForCausalLM` / `AutoModel` を使う方法が案内されている。提示されたREADME抜粋ではCLIの完全なコマンド例は確認できない。

## 変更履歴

- 2027-01-01: 初回登録
