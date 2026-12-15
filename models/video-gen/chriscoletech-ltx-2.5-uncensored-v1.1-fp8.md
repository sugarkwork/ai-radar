---
name: "LTX Video-2.5 Extreme Uncensored Turbo v1.1 (Eros10 NSFW & 4-step LoRA baked-in)"
genre: "video-gen"
url: "https://huggingface.co/ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8"
model: "ChrisColeTech/LTX-2.5-uncensored-v1.1-FP8"
license: "unknown"
flags: ["low-quality", "unverified"]
risk_notes: "Hugging Faceが配布元ページを「Not-For-All-Audiences」かつセンシティブな可能性ありと表示。 README上のlicenseはunknownで、投稿の「$0」から利用許諾や費用条件は確認できない。ローカル実行に必要なVRAM・対応GPU等の具体的条件もREADMEに記載がなく、利用可能なPC環境は不明。"
downloads: 188768
likes: 340
created: "2026-08-11"
updated: "2026-10-15"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/diamai_/status/2131006012337340799"]
fetched_at: "2026-12-15T07:15:12Z"
---

# LTX Video-2.5 Extreme Uncensored Turbo v1.1 (Eros10 NSFW & 4-step LoRA baked-in)

## 出来ること

- 配布者のREADMEは、テキストからの動画生成、画像からの動画生成、動画・音声関連モードを挙げ、音声付き作例と画像動画生成の作例を掲載している。READMEでは、複数のLoRAを統合したモデルと説明し、最大1280×720、24 fpsの設定を推奨している。これらは配布者の説明・設定値であり、独立した性能測定ではない。

## 目的・背景

- 配布者は、本モデルをLTX Video-2.5をベースに複数のファインチューンを統合したv1.1として紹介し、fp8_scaledのTransformerとint8のGemma4 12Bテキストエンコーダーを記載している。速度、指示追従性、画質等への効果の説明は配布者の主張。

## 収録ファイル

- README記載の構成要素はTransformer（約21.5 GB）、テキストエンコーダー（約13.2 GB）、Audio VAE（約365 MB）、Video VAE（約1.47 GB）。配布者は各ファイルのダウンロード先を示している。

## 実行条件

- READMEはComfyUIと更新版のcomfyui-gguf-loaderを使用するとし、ComfyUI Managerでチャンネルを「Channel (remote)」に切り替えて同ローダーの最新nightly版を導入するよう案内している。画像動画生成のワークフローではRTX Super Resolutionノードも使用すると記載。必要GPU、VRAM、OSなどの具体的要件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の案内では、ComfyUIで更新版comfyui-gguf-loaderを導入し、配布ページにリンクされたワークフローを使用する。IC-LoRAを呼び出す場合、プロンプトを[VISUAL]（映像・カメラ動作）、[SPEECH]（発話）、[SOUNDS]（音の説明）のタグで構成する。README推奨値は幅1280×高さ720、124フレーム、24 fps、8ステップ（8〜16）、CFG 1.0（推奨範囲1.0〜4.0）。画像動画生成では8〜12ステップを推奨している。記載は配布者の手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
