---
name: "Comfy-Org/LongCat-Video-Avatar"
genre: "video-gen"
url: "https://huggingface.co/Comfy-Org/LongCat-Video-Avatar"
model: "Comfy-Org/LongCat-Video-Avatar"
license: "mit"
downloads: 166244
likes: 31
created: "2026-11-18"
updated: "2026-11-18"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2123561707868242371"]
fetched_at: "2026-12-25T06:52:41Z"
---

# Comfy-Org/LongCat-Video-Avatar

## 出来ること

- 音声に合わせて人物の動画を生成するLongCat-Video-Avatar 1.6をComfyUIで利用するための重みを配布。原版の作者は音声・テキストからの動画生成、参照画像を加えた生成、動画の継続生成を説明している。口の動きや長尺生成の安定性の改善は原版作者の報告で、当該再パッケージでの独立実測はない。

## 目的・背景

- Comfy OrgがMeituan LongCatの1.6版をComfyUI向けに再構成した配布。原版と配布形式が異なり、INT8 ConvRotの拡散モデルとDMD・OPSDのLoRAを収録する。

## 収録ファイル

- diffusion_models/longcat-avatar-1.6_int8_convrot.safetensors、loras/longcat-avatar-1.6_dmd_lora_rank128_bf16.safetensors、loras/longcat-avatar-1.6_opsd_lora_rank128_bf16.safetensors、text_encoders/umt5_xxl_fp16.safetensors、text_encoders/umt5_xxl_int8_convrot.safetensors、vae/wan_2.1_vae.safetensors。ファイル一覧にはaudio_encoders/whisper_large_v3_encoder_fp16.safetensorsも掲載されている。

## 実行条件

- ComfyUI向け。モデルカードはComfyUI/models/配下の配置先を指定している。音声エンコーダーも配布される。必要なComfyUIの最低バージョン、GPU・VRAMの下限は当該カードに明記されていない。原版のCUDA・PyTorch環境の手順は原版の実行方式向け。配布ページはMITと表示。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの配置図に従い、各重みをComfyUI/models/の対応するサブフォルダーに置く。音声エンコーダーは配布一覧のaudio_encoders/を参照。モデルカードには具体的なワークフローJSONやノード設定が掲載されていないため、利用するワークフローと対応ファイル名を照合する。

## 変更履歴

- 2026-12-25: 初回登録
