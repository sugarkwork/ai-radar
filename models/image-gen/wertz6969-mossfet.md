---
name: "MOSSFET"
genre: "image-gen"
url: "https://huggingface.co/wertz6969/MOSSFET"
model: "wertz6969/MOSSFET"
license: "apache-2.0"
downloads: 7285
likes: 62
created: "2026-12-16"
updated: "2026-12-19"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2133833061431128152"]
fetched_at: "2026-12-24T18:43:58Z"
---

# MOSSFET

## 出来ること

- 作者の説明では、MOSS-Image用のVAEで、FLUX.2の元のエンコーダーと、より深いデコーダーを使う。v2、pruned v2、v1の重みが配布されている。

## 目的・背景

- 作者の説明では、ComfyUI標準のVAEローダーはMOSSFETの追加デコーダーブロックを読み飛ばす場合がある。ComfyUI 0.48.0の標準ローダーについては38個の追加ブロックを読み飛ばすと記載されている。

## 収録ファイル

- 配布ページに `mossfet_v2.safetensors`、`mossfet_v2_pruned.safetensors`、`mossfet.safetensors` の案内がある。ComfyUI用の `comfyui_mossfet.py`、Diffusers用の `mossfet_vae.py` とサンプルワークフローも案内されている。

## 実行条件

- 配布ページのComfyUI手順は、モデルファイルを `ComfyUI/models/vae/` に置き、カスタムノード用ファイルを `ComfyUI/custom_nodes/` に置く構成。pruned版は標準のLoad VAEノードを使うと説明されている。Diffusers例は `OpenMOSS-Team/MOSS-Image-Base`、`torch`、`diffusers`、`huggingface_hub`を使い、CUDAへ移動する。必要なGPU性能や対応OSの網羅的な条件はページに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは作者の説明に従い、ファイル配置後に再起動し、Load MOSSFET VAEで重みを選択してVAE出力をVAE Decodeへ接続する。Diffusersでは配布ページの例のようにMOSS-Image-Baseを読み込み、`load_mossfet_vae`でVAEを差し替える。これらは配布者が掲載した手順であり、独立した実機検証結果ではない。

## 変更履歴

- 2026-12-24: 初回登録
