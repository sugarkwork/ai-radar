---
name: "WAI NSFW Illustrious v8.0 SDXL"
genre: "image-gen"
url: "https://huggingface.co/John6666/wai-nsfw-illustrious-v80-sdxl"
flags: ["unverified"]
risk_notes: "投稿のカスタムキャラクター生成の品質・一貫性はモデルカードに検証結果がない。必要VRAMと対応OSの詳細は記載されていない。ローカル実行時の月額・画像単位の料金は配布元資料で確認できず、機器・電力等の費用は別途発生しうる。元作者のCivitaiページは取得できず、作者側の追加条件は確認できなかった。"
model: "John6666/wai-nsfw-illustrious-v80-sdxl"
downloads: 55903
likes: 61
created: "2024-12-20"
updated: "2024-12-20"
license: "other"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xSWYAM/status/2136039851971772824"]
fetched_at: "2026-12-25T01:12:59+00:00"
---

# WAI NSFW Illustrious v8.0 SDXL

## 出来ること

- テキストプロンプトから画像を生成するSDXL系モデル。配布カードはanime、girls、illustriousのタグを付け、NSFWを含むセンシティブな内容への注意を表示している。画質やキャラクター再現性の定量評価は掲載されていない。

## 目的・背景

- アニメ系画像生成向けのモデルとして紹介されている。カードは作者をWAI0731、ベースモデルをOnomaAIResearch/Illustrious-xl-early-release-v0と記載する。Hugging Faceの配布アカウントはJohn6666。

## 収録ファイル

- Diffusers形式の構成。model_index.jsonはStableDiffusionXLPipeline、UNet、VAE、2系統のテキストエンコーダーとトークナイザー、EulerAncestralDiscreteSchedulerを指定する。重みにはsafetensors形式が使われている。

## 実行条件

- カードの例はPython、PyTorch、diffusers、transformers、accelerateを使用し、CUDAとbfloat16を指定する。Apple向けにはmpsへの切り替えを案内する。ライセンス表示はFair AI Public License 1.0-SD。再配布・改変・ネットワーク提供には同ライセンスの通知・ソース提供条件があり、禁止用途の規定もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードに従いdiffusers、transformers、accelerateを導入し、PyTorchを準備する。DiffusionPipeline.from_pretrainedにJohn6666/wai-nsfw-illustrious-v80-sdxlを指定して読み込み、プロンプトを渡して返り値のimages[0]を取得する。カードにCUDA用のコード例がある。

## 変更履歴

- 2026-12-25: 初回登録
