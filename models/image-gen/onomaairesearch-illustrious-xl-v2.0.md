---
name: "Illustrious XL v2.0-STABLE"
genre: "image-gen"
url: "https://huggingface.co/OnomaAIResearch/Illustrious-XL-v2.0"
model: "OnomaAIResearch/Illustrious-XL-v2.0"
license: "creativeml-openrail-m"
flags: ["unverified"]
risk_notes: "投稿にある画風保持やLoRAの豊富さについて、対象版の品質比較や網羅的な互換性は未確認。動画生成機能は対象版の公式モデルカードに記載がない。必要VRAM・対応OSは不明。"
downloads: 0
likes: 279
created: "2025-04-18"
updated: "2025-04-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/freeman1266/status/2134969057862369290"]
fetched_at: "2026-12-22T14:13:22+00:00"
---

# Illustrious XL v2.0-STABLE

## 出来ること

- イラスト向け画像生成チェックポイント。配布者は v2.0-STABLE について、生成時の挙動が従来版より安定するよう調整したと説明している。動画生成には別の工程が必要。

## 目的・背景

- Illustrious XL 系列の画像生成に利用するモデル。配布者によれば、コサインアニーリングの終盤に相当するチェックポイントを公開しており、従来版との差は通常小さい。

## 収録ファイル

- Illustrious-XL-v2.0.safetensors（6.94 GB）、README.md、.gitattributes。配布ファイル一覧は https://huggingface.co/OnomaAIResearch/Illustrious-XL-v2.0/tree/main を参照。

## 実行条件

- Safetensors 形式の重みを読み込める画像生成環境が必要。モデルカードには最低VRAM、対応OS、ソフトウェアのバージョン指定がない。ライセンス表示は CreativeML Open RAIL-M。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face の Files から対象の safetensors を取得し、対応する画像生成環境でチェックポイントとして読み込む。配布者の生成ガイドは https://www.illustrious-xl.ai/updates/21 を参照。

## 変更履歴

- 2026-12-22: 初回登録
