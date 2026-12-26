---
name: "H3 Image Character Swap V1"
genre: "image-gen"
url: "https://huggingface.co/akatz-ai/MiniMax-H3-Image-Character-Swap-LoRA"
model: "akatz-ai/MiniMax-H3-Image-Character-Swap-LoRA"
license: "other"
flags: ["unverified"]
risk_notes: "利用と再配布にはMiniMax-H3-Image Community License Agreementが適用され、地域制限と別途許諾の要件がある。具体的な適用条件はライセンス本文で確認が必要。"
downloads: 130766
likes: 97
created: "2026-11-20"
updated: "2026-11-20"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/akatz_ai/status/2124202173143880172"]
fetched_at: "2026-12-26T15:00:45Z"
---

# H3 Image Character Swap V1

## 出来ること

- 参照シートのキャラクターで静止画中の人物を置き換える画像編集用LoRA。作者は、キャラクターの顔・衣装・スタイルを移し、元画像のポーズ、構図、照明に沿わせる用途と説明している。ページに掲載された比較は選択例で、作者自身も小さい人物や遮蔽などの確認を勧め、衣装の一部が残る、対象を取り違える等の限界を記載している。

## 目的・背景

- 作者は、既存の動画向けswap LoRAで画像モデルを試した結果に満足せず、MiniMax H3 Image向けに学習したと投稿で説明。投稿には単一のRTX 4090で8,000 stepsとある一方、現在の配布ページはV1をrank 16、画像編集ペアで学習し、最終段階は140ペア・別の検証例18件と記載している。学習記録の違いは解消できていないため、配布ページ記載のV1情報を掲載し、投稿の8,000 stepsは確定仕様として扱わない。

## 収録ファイル

- 配布ページからV1 LoRA（h3_image_character_swap_v1.safetensors）とComfyUIワークフローを参照できる。ベースモデル、Qwen3-VLテキストエンコーダー、H3 Image VAEは別途必要。

## 実行条件

- ページ記載のワークフローはComfyUI 0.45.0、RTX 4090、dynamic VRAMでテスト済み。評価対象はINT8 ConvRotベースの静止画で、BF16や他の量子化は未確認。利用・再配布にはMiniMax-H3-Image Community License Agreementが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 必要ファイルをComfyUIの指定フォルダーに置き、配布ページのワークフローを開く。画像1に置換元、画像2にキャラクター参照を読み込み、プロンプト内で<Picture 1>と<Picture 2>を指定する。複数人がいる画像では位置・服装・行動で対象を特定する。掲載ワークフローの設定はLoRA強度1.0、6 steps、CFG 1、euler/simple、denoise 1.0。

## 変更履歴

- 2026-12-26: 初回登録
