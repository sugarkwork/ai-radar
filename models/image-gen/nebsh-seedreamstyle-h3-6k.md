---
name: "Seedreamstyle-H3-6K"
genre: "image-gen"
url: "https://huggingface.co/Nebsh/Seedreamstyle-H3-6K"
model: "Nebsh/Seedreamstyle-H3-6K"
downloads: 19188
likes: 100
created: "2026-11-19"
updated: "2026-11-20"
license: "other"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/toyxyz3/status/2123492087626924044"]
fetched_at: "2026-12-25T04:53:01+00:00"
---

# Seedreamstyle-H3-6K

## 出来ること

- MiniMax H3 Image用の写真調スタイルLoRA。作者は人物のポートレート、会話、環境を含む場面にSeedream 5.5風の映画的な描写を加える目的で学習したと説明している。作者は20場面の比較と動画での追加実験を掲載している。動画互換性は作者による実験例で、一般的な動作保証は確認していない。

## 目的・背景

- Seedream 5.5のコントラスト、照明、粒状感をMiniMax H3 Imageで表現できるかを試したもの。Seedream 5.5は比較用の参照生成に使われ、LoRAのベースはMiniMax H3 Image。作者によると、初期43画像で2,000ステップ学習後、計1,134組の画像・キャプションで6,000ステップまで継続学習した。比較画像は生成解像度が異なり、同じ数値のシードでもモデル間で同一のノイズや構図にはならない。

## 収録ファイル

- 推奨重みは約149 MBのSeedreamstyle_H3_Resume_6K.safetensors。checkpoints/には2,000～6,000ステップの各版がある。作者によると6Kは直下の重みと同一。README.md、LICENSE、NOTICE、比較ギャラリー、設定マニフェスト、画像・動画の作例も収録されている。

## 実行条件

- MiniMax H3 Imageのベースモデルが必要。作者の検証環境はComfyUIのLoRA Loader（Model Only）とminimax_h3_image_pruned_int8_convrot.safetensors。LoRA強度1.0、LCM、6 steps、CFG 1、scheduler simple。比較ではKJのMiniMaxH3PromptWeightをtextモード、空画像、0～25%で使用。LICENSEはMiniMax-H3-Image Community License Agreement。対象地域からEU、英国、韓国、米国が除外されている。年間売上が100万米ドルを超える場合、または第三者にホストサービスを提供する場合は別途事前の書面許諾が必要。再配布時には契約文とNOTICE等の条件を確認する。GPUメモリの最低要件はこのLoRAのモデルカードに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 利用条件を確認し、推奨6K重みを取得する。ComfyUIでMiniMax H3 Imageを読み込み、LoRA Loader（Model Only）で重みを選び、強度を1.0に設定する。プロンプトの先頭にseedreamstyle.を付け、人物、構図、照明などを記述する。作者の比較設定を出発点に、LoRAなしの出力とも比較する。

## 変更履歴

- 2026-12-25: 初回登録
