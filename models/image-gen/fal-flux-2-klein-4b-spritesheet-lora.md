---
name: "FLUX.2 Klein 4B 2×2 Sprite Sheet LoRA"
genre: "image-gen"
url: "https://huggingface.co/fal/flux-2-klein-4b-spritesheet-lora"
model: "fal/flux-2-klein-4b-spritesheet-lora"
license: "apache-2.0"
downloads: 0
likes: 114
created: "2026-01-19"
updated: "2026-01-21"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122268449938522182"]
fetched_at: "2026-12-21T20:34:24Z"
---

# FLUX.2 Klein 4B 2×2 Sprite Sheet LoRA

## 出来ること

- モデルカードの説明では、1枚のオブジェクト画像から4方向を配置した2×2画像を生成するLoRA。配置は左上が右前方の斜め視点、右上が左前方の斜め視点、左下が左向き側面、右下が上面視点。赤一色の背景を使うと記載されている。これらの機能・出力品質の説明は配布者によるもので、独立した実機検証結果ではない。

## 目的・背景

- 配布者は、ゲーム用スプライトや3Dモデリング用の複数視点参照の作成を用途として挙げている。カードには車両・物体のシートペア48組で学習したとの記載がある。

## 収録ファイル

- 公式リポジトリにはfal.ai向けの `flux-spritesheet-lora.safetensors` とComfyUI向けとして記載された変換済みLoRAファイルがある。

## 実行条件

- モデルカードに記載されたSDK例はfal.aiの `fal-ai/flux-2-klein/4b/base/edit/lora` エンドポイントを使用し、入力画像URL、`2x2 sprite sheet` プロンプト、LoRA scale `1.1` を指定する。例はPythonの `fal_client` を使うが、導入手順、必要なPython・OS・ハードウェア条件はカードに記載がない。fal.ai側の認証や利用料金の条件もここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例に沿う場合、fal.ai SDKの `fal_client.subscribe` を呼び、エンドポイント `fal-ai/flux-2-klein/4b/base/edit/lora`、`prompt: "2x2 sprite sheet"`、`model_name: None`、`loras` に公式LoRAのURLと `scale: 1.1`、`embeddings: []`、`image_urls` に入力画像のURLを指定する。コード例では `with_logs=True` と進捗コールバックも設定する。実行済み手順ではなく、カード記載の例である。

## 変更履歴

- 2026-12-22: 初回登録
