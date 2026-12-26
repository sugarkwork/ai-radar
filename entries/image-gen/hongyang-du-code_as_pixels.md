---
name: "Code as Pixels"
genre: "image-gen"
url: "https://github.com/Hongyang-Du/code_as_pixels"
repo: "Hongyang-Du/code_as_pixels"
license: "unknown"
stars: 360
language: "Python"
created: "2026-12-01"
updated: "2026-12-20"
forks: 18
open_issues: 2
commits_30d: 96
commit_cadence: "daily"
commits_90d: 96
size_kb: 49537
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能・ベンチマーク結果は作者側の説明で、独立した実測結果ではない。モデルごとに必要VRAMやアクセス条件が異なる。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132644826164130003"]
fetched_at: "2026-12-26T12:13:14.662983+00:00"
---

# Code as Pixels

## 出来ること

- READMEでは、凍結済みのフローマッチングモデルを使い、追加学習なしでテキストからの画像生成（T2I）と指示による画像編集（TI2I）を行うフレームワークと説明されている。T2Iでは生成途中の潜在状態を確認し、欠陥が見つかった場合にPythonスクリプトによる修正と再投入を行う。TI2Iでは領域マスクやピクセル下書き、複数の描画モードを用いて編集する。対応モデルとしてREADMEにFLUX.1-dev、Qwen-Image、LongCat-Image、MiniMax-H3-Imageが挙げられている。

## 目的・背景

- READMEでは、画像生成・編集をコードで制御する閉ループ方式として紹介されている。追加学習を行わず、生成途中の確認やコードによる修正を使う設計と説明されている。

## 依存関係

- READMEの導入手順はPython仮想環境と`pip install -e .`または`uv pip install -e .`を使用する。実行にはPyTorchのCUDA環境が必要。VLMバックエンドはOpenAI Responses APIが既定で、Anthropic Messages APIも選択可能と記載されている。

## 実行条件

- READMEはPython 3.10以上とNVIDIA GPU（CUDA対応PyTorch）を必須条件としている。モデルによってVRAM要件やアクセス条件が異なり、例としてFLUX.1-devは約32 GBとHugging Faceトークンが必要、Qwen-Imageは48 GBまたは80 GB、LongCat-Imageは約32 GB、MiniMax-H3-ImageはGPU構成に応じて80 GB級の構成が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に沿ってリポジトリをcloneし、`cd code_as_pixels`の後にPython 3.11の仮想環境を作成して有効化し、`uv pip install -e .`または`pip install -e .`を実行する。GPUや依存状態の確認には`code-as-pixels check`を使う。

## 変更履歴

- 2026-12-26: 初回登録
