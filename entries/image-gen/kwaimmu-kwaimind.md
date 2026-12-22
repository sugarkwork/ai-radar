---
name: "KwaiMind"
genre: "image-gen"
url: "https://github.com/KwaiMmu/KwaiMind"
repo: "KwaiMmu/KwaiMind"
stars: 1212
forks: 68
open_issues: 1
size_kb: 54325
language: "Python"
created: "2026-08-25"
updated: "2026-09-29"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:47:44.826295+00:00"
---

# KwaiMind

## 出来ること

- READMEによると、背景置換、バーチャル試着、商品画像への訴求点表示、商品画像のテキスト編集などの画像編集を対象とする推論コードを提供する。E-com Benchでは11種類・1,100件の画像編集タスクを扱うと説明されている。性能結果はREADME記載の評価条件に基づく著者側の報告であり、ここでは独立に検証していない。

## 目的・背景

- READMEでは、一般的な画像編集ベンチマークと電子商取引向け編集タスクの評価・推論を行うための最小限の推論コードと再現用ランナーを提供すると説明している。モデル重みとベンチマーク画像は別途配布と記載されている。

## 依存関係

- READMEの手順はPython 3.12のconda環境を作成し、requirements.txtをインストールした後、リポジトリを editable install する。KwaiMindのチェックポイントにはtransformerのみが含まれ、Qwen text encoder、VAE、processorの重みはDiffSynth-Studioによってダウンロードされると記載されている。requirements.txtの個別依存パッケージは提示されたREADME本文から確認できない。

## 実行条件

- READMEにはBF16対応のNVIDIA GPUが必要とある。推論用チェックポイントのディレクトリにはdiffusion_pytorch_model.safetensors.index.jsonと、そこから参照される全シャードが必要。ベンチマーク画像とモデル重みは別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：`conda create -n kwaimind python=3.12 -y`、`conda activate kwaimind`、`pip install -r requirements.txt`、`pip install -e . --no-deps`を実行する。続いて`python examples/infer.py --checkpoint /path/to/KwaiMind/checkpoint --manifest examples/manifest.json --output-dir outputs/example`を実行する。独自画像には`--manifest`で指定するJSONを用意し、各項目に`id`、`prompt`、`images`を含める。複数画像の場合は`images`を順序付きリストにする。

## 変更履歴

- 2026-12-22: 初回登録
