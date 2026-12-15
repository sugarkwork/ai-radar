---
name: "HotaruBreedAnima v3.0"
genre: "image-gen"
url: "https://huggingface.co/JujoHotaru/BreedSeriesForAnima"
model: "JujoHotaru/BreedSeriesForAnima"
license: "other"
downloads: 4442
likes: 4
created: "2026-09-23"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "LoRA互換性向上や画質等の調整・改善は作者の説明であり、独立した性能検証結果ではありません。実用時の再現性は未確認です。利用条件はCircleStone Labs Non-Commercial License v1.2に従い、非商用・非本番用途に制限されます。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/JujoHotaru/status/2128484659973812621"]
fetched_at: "2026-12-15T07:57:14.901600+00:00"
---

# HotaruBreedAnima v3.0

## 出来ること

- Animaベースのチェックポイントで、二次元イラスト生成向け。Basic、Soft、Animeの3種類が公開されています。作者は、複数の自作LoRAをマージして画質・色味・陰影・目の形などを調整したと説明しています。画風が強く固定され、プロンプトで画風を変える効果は限定的との注意もあります。

## 目的・背景

- 作者によると、HotaruBreedAnima v3.0はAnima Base 1.0をベースにしています。作者は既存LoRAとの互換性向上などを目的・効果として説明しています。これらの効果は作者の記述であり、独立検証ではありません。

## 収録ファイル

- モデルカードには次の3種類の safetensors が案内されています。
- Basic: `HotaruBreedAnima_v30.safetensors`
- Soft: `HotaruBreedAnima_Soft_v30.safetensors`
- Anime: `HotaruBreedAnima_Anime_v30.safetensors`

## 実行条件

- モデルカードの推奨設定はForge-neo利用を想定し、CLIP `qwen_3_06b_base.safetensors`、VAE `qwen_image_vae.safetensors`、Sampler `ER SDE`、Schedule `Beta`、Steps 20〜50（推奨30）、Shift 3、CFG 3〜6（推奨5）、主に960×1280でのテストと記載されています。HiRes FixではAnima HiRes Fix拡張機能を使い、Denoise Strengthを0.4以下にするよう案内されています。VRAM等のハードウェア要件は記載を確認できませんでした。ライセンスは非商用・非本番利用に制限されています。

対応言語: テキストから画像を生成するモデル。利用者向けプロンプトの対応自然言語は資料から確認できず。（出典: https://huggingface.co/JujoHotaru/BreedSeriesForAnima）
日本語対応: プロンプトの日本語対応は不明。モデルカードは日本語と英語で記載されていますが、これはモデルの入力言語対応の根拠ではありません。（出典: https://huggingface.co/JujoHotaru/BreedSeriesForAnima）

## 使い方

- Forge-neoで使う場合の作者推奨設定を適用します。品質プロンプト例は `masterpiece, score_7, best quality, amazing quality, very aesthetic, absurdres, perfect anatomy, detailed anatomy, perfect symmetrical face, perfect hands, detailed eyes, detailed hair, slender, shiny skin, beautiful skin, extremely detailed background`。ネガティブプロンプト例は `worst quality, low quality, score_1, score_2, score_3, artist name, blurry, jpeg artifacts, bad anatomy, shiny skin, shiny hair, white pupils, blank pupils, pillarbox background, letterbox background, framed background, empty background, simple background, white background` です。後半の行は省略可能とされています。これらは作者の推奨で、出力品質の独立実測を示すものではありません。

## 変更履歴

- 2026-12-15: 初回登録
