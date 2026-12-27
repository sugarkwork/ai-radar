---
name: "Qwen3.8-27B-4bit (MLX)"
genre: "other"
url: "https://huggingface.co/mlx-community/Qwen3.8-27B-4bit"
model: "mlx-community/Qwen3.8-27B-4bit"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にある「32GBメモリのMac / 16GB VRAMのPC」は投稿者の目安。対象リポジトリはMLX形式で、ページ上の説明はApple silicon向け。PCのGPUでそのまま動くことや、推奨構成での実用性は確認されていない。"
downloads: 1523853
likes: 275
created: "2026-08-14"
updated: "2026-11-11"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:32:41.488799+00:00"
---

# Qwen3.8-27B-4bit (MLX)

## 出来ること

- 対象はQwen/Qwen3.8-27Bから変換された4-bit MLXモデル。元モデルの公式カードは、画像・動画を理解するvision-language modelとして説明している。投稿者は中国語の文章作成用途を挙げているが、この利用例は投稿者の説明であり、独立評価ではない。

## 目的・背景

- 投稿者が、家で使うローカルAIの構成例として紹介したモデルの一つ。投稿では32GBメモリのMacまたは16GB VRAMのPCを進階家用の目安としている。

## 収録ファイル

- Hugging Faceのモデルリポジトリに4-bit MLX形式の重み・関連ファイルがある。モデルカード表示のモデル規模は27B、重み容量は16.1 GB。

## 実行条件

- モデルカードはMLXでの利用を案内し、mlx-vlmのインストール例を掲載している。MLX版であるため、投稿記載の一般的なPC構成での互換性は確認できない。

対応言語: 言語別の対応範囲は対象モデルカードおよび確認した公式記述で特定できず、不明。投稿者は中国語文章作成を用途として記載。（出典: https://huggingface.co/mlx-community/Qwen3.8-27B-4bit）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `pip install -U mlx-vlm` の後、`python -m mlx_vlm.generate --model mlx-community/Qwen3.8-27B-4bit --max-tokens 100 --temperature 0.0 --prompt "Describe this image." --image <path_to_image>` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
