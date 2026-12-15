---
name: "Direct3D-v3"
genre: "3d-motion"
url: "https://huggingface.co/Comfy-Org/Direct3D-v3"
model: "Comfy-Org/Direct3D-v3"
license: "mit"
flags: ["unverified"]
risk_notes: "Comfy-Orgのページは再パッケージしたファイルのライセンスをMITと表示しつつ、同梱のDINOv3画像エンコーダーには別途DINOv3 Licenseを明記している。利用するファイルごとの条件を確認すること。実用性・再現性は未確認。"
downloads: 28029
likes: 232
created: "2026-12-03"
updated: "2026-12-12"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/gustavrlo/status/2131754604471980175"]
fetched_at: "2026-12-15T07:00:49Z"
---

# Direct3D-v3

## 出来ること

- ComfyUI向けに再パッケージされたDirect3D-v3モデル。ページはImage-to-3Dモデルとして分類している。

## 目的・背景

- ページの説明では、元モデルの配布元はDreamTechのDirect3D-V3で、DINOv3の画像エンコーダーを使用する。論文はVAEを使わず、符号付き距離関数（SDF）のボクセル空間で拡散モデルを動作させる方式を説明している。これは資料に記載された技術背景であり、性能の独立検証ではない。

## 収録ファイル

- ページにはdiffusion_models用の512・1024・1536解像度のfp16およびint8_convrotファイルと、clip_vision用のdino_v3_vit_h_bf16.safetensorsが掲載されている。mainブランチの表示には1.1版のファイルもあるため、実際のファイル名は現在のリポジトリ表示で確認する。

## 実行条件

- ComfyUI環境が必要。ページはGPU、VRAM、OS、ComfyUIの最低バージョンや依存パッケージを明記していない。実行条件の詳細は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページの指示に従い、diffusion_models内のDirect3D-v3 safetensorsをComfyUI/models/diffusion_models/へ、dino_v3_vit_h_bf16.safetensorsをComfyUI/models/clip_vision/へ配置する。ページは配置先を示すが、具体的なワークフロー操作や実行確認までは記載していない。

## 変更履歴

- 2026-12-15: 初回登録
