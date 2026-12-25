---
name: "MLX-LM"
genre: "model-serving"
url: "https://github.com/ml-explore/mlx-lm"
repo: "ml-explore/mlx-lm"
license: "MIT"
stars: 8080
language: "Python"
created: "2025-03-11"
updated: "2026-12-17"
forks: 1331
open_issues: 380
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 54
size_kb: 3622
archived: false
flags: ["unverified"]
risk_notes: "提示されたREADME本文は「Large Models」節の途中で終わっている。対応する自然言語、日本語対応、詳しい実行条件は提示範囲から確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136476559628476731"]
fetched_at: "2026-12-25T23:19:32.985585+00:00"
---

# MLX-LM

## 出来ること

- Apple silicon上でMLXを使い、LLMのテキスト生成とファインチューニングを行うPythonパッケージ。READMEにはHugging Face Hubとの連携、モデルの量子化・アップロード、分散推論とファインチューニングも記載されている。

## 目的・背景

- Apple silicon上で大規模言語モデルを実行・調整するためのツール。

## 依存関係

- READMEはMLXを使用すると説明している。モデルの利用ではHugging Face Hubから取得できるMLX互換モデルを指定できる。追加の依存パッケージ一覧は提示された本文では確認できない。

## 実行条件

- READMEに明記された対象はApple silicon。pipまたはcondaでパッケージを導入する手順がある。必要なOS版、Python版、メモリ量などの詳細条件は提示範囲から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は `pip install mlx-lm` の後、`mlx_lm.generate --prompt "How tall is Mt Everest?"` を実行する。チャットREPLは `mlx_lm.chat`。モデルを指定する場合は `--model` を使う。

## 変更履歴

- 2026-12-25: 初回登録
