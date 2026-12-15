---
name: "MiniMax H3 Temporal Upscaler 4x V2"
genre: "video-gen"
url: "https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x"
model: "BobMcoy/MinimaxH3_Temporal_Upscaler4x"
license: "cc-by-nc-4.0"
downloads: 0
likes: 39
created: "2026-12-08"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "配布者による画質改善の説明は独立に検証していない。Hugging Faceページではダウンロード数は追跡されないと表示される。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/hiwise_aigc/status/2132656893885591652"]
fetched_at: "2026-12-15T06:52:55Z"
---

# MiniMax H3 Temporal Upscaler 4x V2

## 出来ること

- MiniMax H3向けの時間方向4倍潜在アップスケーラ。配布者は、17フレーム区画ごとに潜在空間で動きを評価し、静かな区画は1倍、動きに応じて2～4倍へ拡張すると説明している。V2には残像軽減用のDeGhostTemporalBridgeを追加したとの記載がある。これらは配布者の説明であり、独立した画質検証結果ではない。

## 目的・背景

- 配布者によると、MiniMax H3の3D Video VAEは動画を時間方向に4倍圧縮し、速い動きやカメラ移動で残像が生じる場合がある。本モデルは潜在空間で動きのある区画を処理する目的で提供されている。

## 収録ファイル

- モデルカードの推奨V2重みは `minimax_h3_temporal_upscaler_4x_desmear_v2_bf16.safetensors`（659.0 MB）。V1と上流ベース重みも掲載。モデルカードとページにCC BY-NC 4.0（非商用）と記載。

## 実行条件

- ComfyUI用ノードパック v2.0.0以降が必要。最小サンプルワークフローはComfyUI Core v0.48以降のみとモデルカードに記載。高解像度の追加ワークフローには別の空間アップスケーラ重み等が挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順: 1. `ComfyUI/custom_nodes`で `git clone https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler.git` を実行してノードパックを導入。2. V2重みを `ComfyUI/models/h3_temporal_models/minimax_h3_temporal_upscaler_4x_desmear_v2_bf16.safetensors` に配置。3. ComfyUIを再起動し、ノードパックの `workflows/` にあるワークフローを読み込む。手順は一次資料に記載されているが、こちらでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
