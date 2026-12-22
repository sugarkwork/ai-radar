---
name: "gguf-neuron-explorer"
genre: "eval"
url: "https://github.com/balaena01/gguf-neuron-explorer"
repo: "balaena01/gguf-neuron-explorer"
stars: 117
forks: 14
open_issues: 1
size_kb: 13354
language: "Python"
created: "2026-10-26"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 34
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/BIGBULLapp/status/2121385251842773267"]
fetched_at: "2026-12-21T06:55:50.003331+00:00"
---

# gguf-neuron-explorer

## 出来ること

- GGUFモデルのMLPニューロンを順位付けし、出力方向を操作できる。ランダム方向との比較、制御ベクトルの書き出し、3D Web UI、MCP経由の操作をREADMEが説明している。モデルの対応構造によって書き出し形式の制約が異なる。

## 目的・背景

- ニューロンや残差方向が生成結果に与える影響を調べ、操作による変化と能力・perplexityへの影響を比較するためのツール。READMEではランダム対照を用いる評価方法も説明している。

## 依存関係

- llama.cppをllama-cpp-python経由で利用する。複数GPUではCUDAまたはROCmの異なるPython環境からworkerを起動できるとされる。具体的なバージョン要件は提供README範囲では不明。

## 実行条件

- GGUFモデルを使用する。音声入力には音声対応モデルとmmprojが必要。QwenとGemmaはREADME記載のFFN down bias統合対象外。制御ベクトルで表現できない条件付き操作にはgne serve --openaiを使う。OS・最低メモリ要件は提供範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- gne infoでモデルのGPU/CPU分割を確認する。README記載のgne steer --contrastで操作とランダム対照を比較し、レシピを対応形式へ出力する。評価にはgne evalを使用する。インストール手順と完全な引数は提供README範囲に含まれていない。

## 変更履歴

- 2026-12-22: 初回登録
