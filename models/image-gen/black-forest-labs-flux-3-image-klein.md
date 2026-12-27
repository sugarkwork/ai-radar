---
name: "FLUX 3 Image Klein"
genre: "image-gen"
url: "https://huggingface.co/black-forest-labs/flux-3-image-klein"
model: "black-forest-labs/flux-3-image-klein"
license: "other"
downloads: 129323
likes: 1425
created: "2026-10-13"
updated: "2026-11-19"
flags: ["unverified"]
risk_notes: "GPU・生成時間・出力品質の数値は記事の投稿者による自己報告。画像比較は各モデル1枚で、独立実測や再現性は確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:05:56.973189+00:00"
---

# FLUX 3 Image Klein

## 出来ること

- 配布元のモデルカードによると、テキストからの画像生成、指示による画像編集、最大10枚の参照画像を使った合成、プロンプト中のバウンディングボックスによるレイアウト指定に対応。記事では、ComfyUIで黒板の日本語を含む画像を生成した所見が報告されている。

## 目的・背景

- 記事は、1TB分のローカルモデル候補13本をRTX 5060 Ti 16GB×2・RAM 64GBのPCに導入した検証記録。FLUX 3 Image Kleinについては、ComfyUIでの設定、生成時間、VRAM使用量、日本語文字の出力所見を掲載している。

## 収録ファイル

- モデル配布ページにはBF16のモデルとFP8・NVFP4版、Qwen3-VL-4B-Instructテキストエンコーダ、画像オートエンコーダが記載されている。記事ではint8の本体・テキストエンコーダと共有VAE等を使ったと報告。

## 実行条件

- 配布元は、対応するチェックポイント形式とflow-map samplingを扱える推論実装が必要と説明。記事の投稿者はWindows、ComfyUI v0.48.0、PyTorch 2.14.1+cu130、GPU 1枚の設定で実行したと報告。記事条件での実機動作は投稿者の報告であり、独立確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元は、短い入力文では汎用的な出力になりやすいため、prompt upsamplerで情景説明を拡張してから使うよう案内している。記事では公式の書き直し用システムプロンプトを使い、英語の情景説明に展開して生成したと記載。投稿者の環境では生成全体19秒、ピークVRAM約14GBだったとの報告がある。

## 変更履歴

- 2026-12-27: 初回登録
