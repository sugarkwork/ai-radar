---
name: "Qwen3.5-9B MiniMax-H3 Conditioning（Projection + LoRA）"
genre: "other"
url: "https://huggingface.co/Alissonerdx/Qwen3.5-9B-Minimax-H3"
model: "Alissonerdx/Qwen3.5-9B-Minimax-H3"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "類似度・動画指標や参照画像の忠実度向上は配布者が掲載した評価値・説明であり、独立した実測として確認していない。評価条件の詳細と第三者環境での再現性は未確認。"
downloads: 0
likes: 43
created: "2026-11-24"
updated: "2026-11-25"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/aiaicreate/status/2125723643510698096"]
fetched_at: "2026-12-29T04:06:21Z"
---

# Qwen3.5-9B MiniMax-H3 Conditioning（Projection + LoRA）

## 出来ること

- 配布ページの説明では、Qwen/Qwen3.5-9BをMiniMax-H3 Ref2VA向けのマルチモーダル条件付けエンコーダーとして使うためのprojection重みとLoRA重みを提供する。テキストと参照画像（`<Picture 1..N>`）を扱う構成。参照画像の忠実度向上などの効果は配布者の説明・評価値で、独立検証はしていない。

## 目的・背景

- 配布者は、Qwen3.5-9Bの出力をMiniMax-H3側の表現空間へ合わせる目的で、4096→5120 projectionとrank-16 LoRAを共同学習したと説明している。LoRAは視覚mergerと複数の言語層に適用すると記載。

## 収録ファイル

- ルートに`minimax_h3_qwen3.5_9b_projection.safetensors`と`minimax_h3_qwen3.5_9b_lora.safetensors`を掲載。v1の重みとv2名の重みもファイル一覧にある。モデルカードはv2を最新の既定重みとし、ComfyUIカスタムノードが重みを自動ダウンロードすると説明している。

## 実行条件

- ComfyUIで`alisson-anjos/ComfyUI-Qwen3.5-H3`を使用し、ベースモデルに`Qwen/Qwen3.5-9B`を使う構成。モデルカードはカスタムノードv0.2.7以降への更新を案内している。必要なハードウェア、VRAM、具体的な導入手順はこのモデルカードでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIの`ComfyUI-Qwen3.5-H3`ノードでこのモデルカード記載のprojection/LoRA重みを使い、Qwen/Qwen3.5-9BをMiniMax-H3 Ref2VA向け条件付けエンコーダーとして構成する。v2重みを選ぶ場合は、モデルカードの案内に従いカスタムノードv0.2.7以降を利用する。詳細な操作は[カスタムノードの配布元](https://github.com/alisson-anjos/ComfyUI-Qwen3.5-H3)を参照。

## 変更履歴

- 2026-12-29: 初回登録
