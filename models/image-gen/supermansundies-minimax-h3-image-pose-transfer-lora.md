---
name: "Minimax H3 Image Pose Transfer LoRA"
genre: "image-gen"
url: "https://huggingface.co/supermansundies/Minimax-H3-Image-Pose-Transfer-Lora"
model: "supermansundies/Minimax-H3-Image-Pose-Transfer-Lora"
license: "apache-2.0"
downloads: 5952
likes: 115
created: "2026-11-25"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "「専用トリガーワード不要」は投稿者の説明。モデルカードはトリガー欄に「n/a」を案内している。必要なGPUメモリや依存パッケージのバージョン要件はカードに記載がなく、実用上の再現性は未確認。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125496853714407787"]
fetched_at: "2026-12-28T16:02:37+00:00"
---

# Minimax H3 Image Pose Transfer LoRA

## 出来ること

- モデルカードの説明では、参照画像のポーズを対象画像へ移すMiniMax H3 Image用LoRAです。例のプロンプトはPicture 2の人物・キャラクターをPicture 1のポーズにし、Picture 2の背景を保つよう指示しています。

## 目的・背景

- 作者はポーズ転送用途として公開しています。投稿者はFizgigで学習したと述べていますが、学習手順や独立した確認資料はモデルカード上で確認できません。

## 収録ファイル

- Hugging FaceのFiles & versionsタブからLoRAをダウンロードできます。モデルカードのライセンス表示はApache-2.0です。

## 実行条件

- モデルカードのDiffusers例では、Comfy-Org/MiniMax-H3-ImageをDiffusionPipelineで読み込み、このLoRAをload_lora_weightsで追加します。例はtorch.bfloat16とdevice_map="cuda"を指定し、diffusers、transformers、accelerateの導入を案内しています。必要なGPUメモリ、対応バージョン、代替デバイスでの実行可否は記載から確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Diffusers例では、ベースモデルを読み込みLoRAを適用した後、「Put the person/character from Picture 2 into the reference pose shown in Picture 1. Preserve the background from Picture 2.」というプロンプトを実行します。モデルカードはトリガー欄に「n/a」を案内しています。

## 変更履歴

- 2026-12-28: 初回登録
