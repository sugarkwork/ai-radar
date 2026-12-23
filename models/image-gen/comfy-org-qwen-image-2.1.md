---
name: "Qwen-Image 2.1 (ComfyUI Repackaged)"
genre: "image-gen"
url: "https://huggingface.co/Comfy-Org/Qwen-Image-2.1"
model: "Comfy-Org/Qwen-Image-2.1"
license: "other"
flags: ["unverified"]
risk_notes: "投稿はfp8重みと述べるが、配布カードの主要モデル一覧はbf16とint8_convrot。fp8の配布は同カードで確認できないため記載を除いた。商用利用には別途ライセンスが必要。"
downloads: 10711763
likes: 1414
created: "2026-09-15"
updated: "2026-10-29"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122910452586041812"]
fetched_at: "2026-12-23T13:12:00Z"
---

# Qwen-Image 2.1 (ComfyUI Repackaged)

## 出来ること

- ComfyUI向けの画像生成・編集用重み。Turbo、LoRA、ControlNet用パッチ、プロンプト拡張モデルも収録。配布カードは背景除去を含むワークフローを案内している。

## 目的・背景

- Qwen-Image-2.1の重みをComfyUI向けに再パッケージした配布物。作者はTurboモデルまたはTurbo LoRAを高速推論向けに案内している。速度の実測値は確認していない。

## 収録ファイル

- diffusion_modelsにbf16・int8_convrotの通常版とTurbo版、lorasにステップ数別の重み、model_patchesにControlNet用重み、text_encodersにQwen3-VLとプロンプト拡張用モデル、vaeにbf16 VAEを配置する構成。

## 実行条件

- ComfyUI向け。モデルごとに対応するテキストエンコーダーとVAEを選ぶ。必要なVRAM、OS別の最低条件、ComfyUI最低バージョンは配布カードに明記されていない。Qwen Research Licenseは研究・評価目的の非商用利用を許諾し、商用利用には別途許諾を要求する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布カードのフォルダー構成に従い、各safetensorsをComfyUI/models配下へ配置する。カードからText to ImageまたはImage EditのJSONテンプレートを開き、対応する重みを選択する。プロンプト拡張にはGenerate Textノードを使用する。

## 変更履歴

- 2026-12-23: 初回登録
