---
name: "生成AI研究室(209) ComfyUI v0.49.0——Seamless Tiling、Chatノード、CUDA graphsなどの変更点解説"
genre: "article"
url: "https://make-profit.net/2026/12/16/genai-lab-209-comfyui-v0-49-0-dec-15-45-commits-after-v0-48-0-seamless-tiling-nodes-support-minimax-h3-core-chat-and-chat-input-nodes-one-run-one-turn-cuda-graphs-ltxav-qwen-image-2-1-krea2-direct3d-v/"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2132949632976363932"]
fetched_at: "2026-12-26T07:34:34.349472+00:00"
---

# 生成AI研究室(209) ComfyUI v0.49.0——Seamless Tiling、Chatノード、CUDA graphsなどの変更点解説

## テーマ

- ComfyUI v0.49.0で追加・変更された機能を、v0.48.0からの差分を中心に解説する記事。Seamless Tiling関連ノード、Chat / Chat Input、CUDA graphsの対象モデル、Direct3D-V3とSAM 3系の修正などを扱う。

## 著者の主張

- 記事は、Seamless Tiling、Seamless Tiling (VAE)、Offset Imageの3ノードの役割と設定を説明し、MiniMax H3を含む複数モデルを対象として挙げる。また、Chat / Chat Inputはワークフロー中に人の入力を待てる仕組みで、1回の実行が会話の1ターンになると説明。CUDA graphsについてはLTXAV、Qwen Image 2.1、Krea 2を挙げ、cudaMallocAsyncが必要と記載している。著者はH3で継ぎ目のない動画潜在を作れる可能性を述べる一方、その点は自身で未検証としている。

## 裏取り・注意点

- ComfyUI公式v0.49.0リリースノートはSeamless Tilingノードと対応モデル群、Chat / Chat Inputの追加、LTXAV・Qwen Image 2.1・Krea 2向けCUDA graphs、SAM3関連修正を記載している。公式資料で確認できるのは機能追加・対応範囲の告知であり、特定環境での実用性や出力品質を独立に実測した結果ではない。H3で継ぎ目のない動画が得られるという効果は記事著者の説明で、記事内でも未検証とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 解説記事: https://make-profit.net/2026/12/16/genai-lab-209-comfyui-v0-49-0-dec-15-45-commits-after-v0-48-0-seamless-tiling-nodes-support-minimax-h3-core-chat-and-chat-input-nodes-one-run-one-turn-cuda-graphs-ltxav-qwen-image-2-1-krea2-direct3d-v/
ComfyUI公式リリースノート: https://github.com/Comfy-Org/ComfyUI/releases

## 変更履歴

- 2026-12-26: 初回登録
