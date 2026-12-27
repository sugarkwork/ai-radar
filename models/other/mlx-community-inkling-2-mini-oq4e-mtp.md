---
name: "Inkling-2-Mini-oQ4e-mtp"
genre: "other"
url: "https://huggingface.co/mlx-community/Inkling-2-Mini-oQ4e-mtp"
model: "mlx-community/Inkling-2-Mini-oQ4e-mtp"
license: "apache-2.0"
downloads: 40128
likes: 106
created: "2026-11-21"
updated: "2026-11-21"
flags: ["unverified"]
risk_notes: "投稿では64GBメモリのMacを推奨しているが、対象チェックポイントの保存容量は約16.8GBで、実行時に必要なメモリ量はモデルカードに明記されていない。元モデルの公式カードはApple Siliconで32GB以上をサポート対象として挙げるが、この量子化版での実用・再現性は未確認。日本語の明示的な対応記述は確認できず、対応言語は不明。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:35:41.098415+00:00"
---

# Inkling-2-Mini-oQ4e-mtp

## 出来ること

- 画像とテキストを入力し、テキストを生成するマルチモーダルモデル。対象チェックポイントはInkling-2-Miniを混合精度で量子化したMLX版で、言語モデル、視覚エンコーダー、oMLX Lightning MTP用のDSparkドラフトを含む。

## 目的・背景

- 投稿者は、個人の創作環境向けモデル一覧の一つとして本モデルを挙げ、画像理解用途として紹介している。モデルカードではInkling-2-Miniを基にしたMLXチェックポイントと説明している。

## 収録ファイル

- モデルカード記載の構成は言語モデル、視覚エンコーダー、DSparkドラフト。合計サイズは16.847 GB（約15.690 GiB）。

## 実行条件

- oMLX 0.8.1以降が必要とモデルカードに記載。MLXの利用例ではmlx-vlmをインストールして対象リポジトリをloadする手順が示されている。投稿の64GBメモリ推奨は投稿者の構成案であり、対象チェックポイント固有の実行時メモリ要件としては確認できていない。

対応言語: 元モデルの公式カードは「English, general multilingual support」とするが、対象MLX量子化版で個別に確認された対応言語一覧はない。（出典: https://huggingface.co/thinkingmachines/Inkling-2-Mini）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では`pip install --upgrade mlx-vlm`の後、`mlx_vlm`から`load("mlx-community/Inkling-2-Mini-oQ4e-mtp")`でモデルとプロセッサを読み込み、画像とプロンプトを渡して生成する。カード記載の手順であり、ここでは実機動作を検証していない。

## 変更履歴

- 2026-12-27: 初回登録
