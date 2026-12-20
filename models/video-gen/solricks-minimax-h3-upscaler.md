---
name: "MiniMax H3 Upscaler"
genre: "video-gen"
url: "https://huggingface.co/SOLRICKS/MiniMax-H3-Upscaler"
model: "SOLRICKS/MiniMax-H3-Upscaler"
license: "other"
downloads: 10416
likes: 14
created: "2026-11-05"
updated: "2026-11-28"
flags: ["unverified"]
risk_notes: "ComfyUIや依存モデルの必要バージョン、ハードウェア要件はページ上で確認できない。記載されたワークフローの実用性・再現性は未確認。ファイルごとにライセンスが異なり、INT8 refinerにはMiniMax H3 Community Licenseが適用されるため、利用前に各条件を確認すること。"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xSWYAM/status/2133870877276065904"]
fetched_at: "2026-12-20T08:30:53.315097+00:00"
---

# MiniMax H3 Upscaler

## 出来ること

- モデル提供者は、既存のMiniMax H3動画をlatent upscalerで拡大し、H3 LoRAでディテールを補うComfyUI用のカスタムノードと説明している。ページ掲載の比較例では1376×768から1952×1088への拡大を示す。これらは提供者の説明・例であり、独立した品質評価ではない。

## 目的・背景

- 既存のH3動画の解像度を上げ、ディテールを補うためのモデルファイルとComfyUIワークフローを提供する。モデル提供者の説明では、ノードはComfyUI内蔵のモデル実装を使い、画像と音声を返す。

## 収録ファイル

- モデルカードには `h3_upscale_refiner_int8.safetensors`（`ComfyUI/models/loras/`）、`minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors`（`ComfyUI/models/latent_upscale_models/`）、`MiniMax_H3_Upscaler.json`（ComfyUIで読み込み）、`MiniMax_H3_Upscaler_API.json`（APIクライアント）が記載されている。別途MiniMax H3 FL2VA diffusion modelとH3 video VAEが必要で、このリポジトリには同梱されない。例のMP4出力にはVideoHelperSuiteを使う。ファイルのライセンスは一律ではない。

## 実行条件

- ComfyUIとMiniMax H3 FL2VA diffusion model、H3 video VAEが必要。例ではVideoHelperSuiteをMP4出力に使う。モデルカードは必要なComfyUI・依存モデルのバージョンやハードウェア要件を特定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順：ComfyUIキャンバスの空き領域をダブルクリックし、`solricks`で検索してMiniMax H3 Upscalerノードを選ぶ。2つのモデルファイルを指定フォルダーに置き、`MiniMax_H3_Upscaler.json`を読み込む。入力動画を選び、インストール済みのdiffusion modelとVAEのファイル名を指定する。ノードでFP16 latent upscalerと`h3_upscale_refiner_int8.safetensors`を選択する。まず2.0 megapixelsでtemporal chunkingとspatial tilingを有効にする。出力寸法は入力以上とし、H3の32ピクセルグリッドにスナップする。モデル提供者は、generation/Turbo/style LoRAを使わないよう案内している。ワークフローでは入力FPSを維持し、音声を通過させる。

## 変更履歴

- 2026-12-20: 初回登録
