---
name: "Ming-Image-0.2-Design ComfyUI Quants"
genre: "image-gen"
url: "https://huggingface.co/kush2000/Ming-Image-0.2-Design-ComfyUI-Quants"
model: "kush2000/Ming-Image-0.2-Design-ComfyUI-Quants"
license: "mit"
downloads: 0
likes: 8
created: "2026-11-26"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "低VRAMでの動作、生成速度・品質、2K文字描画の効果は配布者が記載した結果で、独立した再現確認はありません。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/sep_is_heim/status/2126453932071571759"]
fetched_at: "2027-01-02T07:43:11Z"
---

# Ming-Image-0.2-Design ComfyUI Quants

## 出来ること

- Ming-Image-0.2-DesignのComfyUI向け量子化版を使った画像生成。READMEにはW4A8、W3A8などのテキストエンコーダーと拡散モデル、VAE、ComfyUIワークフローが案内されている。配布者は標準ComfyUIでカスタムノード不要としている。

## 目的・背景

- 配布者は、モデル一式の容量を抑えてVRAMの少ない環境でも使えるようにすることを目的として説明している。容量削減率や生成品質に関する記述は配布者の説明で、独立検証済みの結果ではない。

## 収録ファイル

- READMEに、量子化済みテキストエンコーダーと拡散モデル（`.safetensors`）、VAE、ComfyUI用ワークフロー、サンプル画像、ベンチマーク関連ファイルの記載がある。個別ファイルの選択はREADMEのハードウェア別推奨表を参照。

## 実行条件

- README記載ではComfyUI 0.46.0以上。配布者はNVIDIAおよびAMD ROCmで利用可能としており、VRAM別の構成例を示している。具体的な環境別の互換性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの手順: 選んだエンコーダーを`ComfyUI/models/text_encoders/`、拡散モデルを`ComfyUI/models/diffusion_models/`、VAEを`ComfyUI/models/vae/`に置き、`workflows/`内のワークフローJSONをComfyUIに読み込む。

## 変更履歴

- 2027-01-02: 初回登録
