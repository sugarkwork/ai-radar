---
name: "StoryDiffusion"
genre: "image-gen"
url: "https://github.com/HVision-NKU/StoryDiffusion"
repo: "HVision-NKU/StoryDiffusion"
flags: ["unverified"]
risk_notes: "READMEでは動画生成モデルのソースコードと事前学習済み重みは未公開（TODO）とされている。漫画生成コードの提供は記載されているが、動画生成機能の利用条件は確認できない。"
stars: 6517
forks: 651
open_issues: 119
size_kb: 23280
language: "Jupyter Notebook"
created: "2024-04-21"
updated: "2024-09-26"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:25:01.526428+00:00"
---

# StoryDiffusion

## 出来ること

- 公式READMEは、長い連続画像でキャラクターの一貫性を保つ画像生成と、条件画像間の動きを予測する動画生成を説明している。漫画生成コードとGradioデモのソースコードは公開済みと記載されている一方、動画生成モデルのソースコードと事前学習済み重みは未公開とされている。効果の説明は開発者によるもので、独立した実測結果ではない。

## 目的・背景

- 長い系列の画像・動画生成で一貫性を扱うことを目的とするプロジェクト。READMEは画像生成向けのConsistent Self-Attentionと、条件画像間の動きを予測するMotion Predictorの2要素を挙げている。

## 依存関係

- README記載の前提はPython 3.8以上とPyTorch 2.0.0以上。推奨手順ではPython 3.10のconda環境を作成し、リポジトリのrequirements.txtをインストールする。

## 実行条件

- READMEは低GPUメモリ版をTesla A10（GPUメモリ24GB、RAM 30GB）のマシンでテストし、GPUメモリ20GB超での動作を想定すると説明している。これはREADME上の開発者報告であり、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`conda create --name storydiffusion python=3.10`、`conda activate storydiffusion`、`pip install -U pip`、`pip install -r requirements.txt`。漫画生成は`Comic_Generation.ipynb`を開いて実行する方法と、`python gradio_app_sdxl_specific_id_low_vram.py`でローカルGradioデモを起動する方法が案内されている。

## 変更履歴

- 2026-12-20: 初回登録
