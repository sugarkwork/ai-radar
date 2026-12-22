---
name: "AmaFloatで拡散モデルを圧縮した際のVRAM使用量と処理時間の比較"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yq20du/i_tried_compressing_diffusion_models_without/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "比較値は記事投稿者による測定報告で、独立実測ではない。測定条件はモデルごとに異なり、FLUX.2 Klein 4BはT4上でtransformerのみを合成入力で測定したと記載されている。記事ではチェックポイントはComfyUIのdrop-in置換ではなく、重みの復元とAmaFloat runtimeが必要とされる。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134972285421256931"]
fetched_at: "2026-12-22T02:04:45.834667+00:00"
---

# AmaFloatで拡散モデルを圧縮した際のVRAM使用量と処理時間の比較

## テーマ

- AmaFloatを使った拡散モデルの重み圧縮について、投稿者が報告したVRAM使用量と処理時間の比較。記事では、重みを圧縮した状態でVRAMに保持し、推論中に展開する方式と説明している。

## 著者の主張

- 投稿者の測定報告では、Z-Image-Turbo（FP32、1024×1024、9 steps）のピークVRAMは29.75 GiBから14.94 GiB、画像あたりの時間は17.46秒から17.99秒。Qwen-Image-2512（BF16、1024×1024、50 steps）は44.28 GiBから33.76 GiB、23.13秒から28.65秒。FLUX.2 Klein 4Bでは、1024×1024時のピークVRAMが12.07 GiBから10.17 GiB、forward passが2361 msから2492 msと報告されている。記事によれば、Z-ImageとQwenの出力画像tensorのSHA-256は試した2つのseedで一致し、FLUXでは各精度内でtransformer出力が一致したという。これらは著者による報告であり、独立した実測結果ではない。

## 裏取り・注意点

- 記事に示された手順・測定条件そのものを出典として扱う。L40Sの測定はbatch size 1、CFG off、seed 42と43、ウォームアップ3 stepsで、生成時間にはVAE decodingを含み、モデル読み込み・圧縮・prompt encodingを含まない。ピークVRAMはNVMLで5 msごとに測定したと記載されている。FLUX.2 Klein 4BはGoogle ColabのTesla T4でtransformerのみを合成入力で測定し、メモリ測定はBF16、時間測定はFP16とされる。投稿者自身も、Z-Imageの14.94 GiBというピーク値だけでは16GBカードでpipeline全体が動くとは限らないと述べている。公式READMEはAmaFloatの拡散モデル機能とComfyUI連携を説明しているが、記事掲載の個別比較値を独立検証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://www.reddit.com/r/StableDiffusion/comments/1yq20du/i_tried_compressing_diffusion_models_without/
AmaFloat公式リポジトリREADME: https://github.com/AmaLS367/AmaFloat

## 変更履歴

- 2026-12-22: 初回登録
