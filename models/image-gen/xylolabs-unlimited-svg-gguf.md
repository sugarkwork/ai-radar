---
name: "Unlimited-SVG-GGUF"
genre: "image-gen"
url: "https://huggingface.co/Xylolabs/Unlimited-SVG-GGUF"
model: "Xylolabs/Unlimited-SVG-GGUF"
license: "mit"
downloads: 41331
likes: 42
created: "2026-12-01"
updated: "2026-12-29"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2138438306761253052"]
fetched_at: "2026-12-31T21:01:48+00:00"
---

# Unlimited-SVG-GGUF

## 出来ること

- 画像を入力し、編集可能なSVGコードとして出力する画像・テキストモデル。配布元はBaiduのUnlimited-SVGをllama.cpp向けにGGUF量子化したものと説明している。

## 目的・背景

- ローカルのllama.cppでBaidu Unlimited-SVGを使うためのGGUF配布。配布元の説明では、画像投影器は画像を分割せず2048×2048の1ビューとして処理する。

## 収録ファイル

- 量子化重み（Q8_0、Q6_K、Q5_K_M、Q4_K_M、IQ4_XS）、画像投影器（BF16およびQ8_0）、重要度行列、llama.cpp用投影器パッチを含む。配布元のカードにはQ8_0重み3.13 GB、投影器ファイル名、評価表が掲載されている。

## 実行条件

- 配布元の手順はllama.cppの指定コミット ce94c097bc2e6d8023728ce9f85de8247264d8b7 と同配布物のパッチを使用し、llama-mtmd-cliをビルドする。画像は透明部分を白に合成し、灰色背景で2048×2048にパディングする手順。Q8_0は8 GB GPUと32Kコンテキストに収まると配布元が記載。Pillowが画像前処理手順の依存。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の手順では、llama.cppを指定コミットに切り替え、配布物の llama.cpp-unlimited-svg.patch を適用して llama-mtmd-cli をビルドする。入力画像を透明部分は白に合成して2048×2048に整形し、画像を指定してプロンプト ` SVG:`、`--chat-template deepseek-ocr`、`--temp 0`、`-c 32768` などで実行し、出力をSVGファイルに保存する。GPUビルド例としてNVIDIA CUDAオプションも示されている。

## 変更履歴

- 2026-12-31: 初回登録
