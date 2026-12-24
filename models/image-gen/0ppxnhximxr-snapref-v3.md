---
name: "SnapRef v3"
genre: "image-gen"
url: "https://huggingface.co/0ppxnhximxr/snapref-v3"
model: "0ppxnhximxr/snapref-v3"
license: "other"
downloads: 30305
likes: 117
created: "2026-12-12"
updated: "2026-12-12"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2133833061431128152"]
fetched_at: "2026-12-24T18:43:13Z"
---

# SnapRef v3

## 出来ること

- Anima向けの参照画像アダプター。モデルカードでは、キャラクター参照、画風参照、両者の組み合わせに加え、最大2人のキャラクターを別々の参照画像から生成する使い方を案内している。

## 目的・背景

- 作者は、v3を複数のモードと2キャラクター用ブランチを1つのアダプターファイルにまとめた安定版として紹介している。学習画像数や旧版より改善したとの説明は配布者の主張。

## 収録ファイル

- モデルカード記載: BF16重み snapref_v3.safetensors（約764 MB）、任意のFP8重み snapref_v3_fp8.safetensors（約392 MB）、ComfyUIノード comfyui/snapref/、ワークフロー workflows/、チェックサムとライセンス資料。

## 実行条件

- カードのQuick startでは、ComfyUI、Anima base v1.0、そのテキストエンコーダーとVAEが必要。FP8版も推論時にはBF16へ戻すと説明されている。必要なGPUなどの具体的なハードウェア条件はカードに明記されていない。重みはCircleStone Labs Non-Commercial License v1.2に基づく派生物で、非商用利用のみと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順: 1) ComfyUIにAnima base v1.0とテキストエンコーダー、VAEを導入。2) リポジトリの comfyui/snapref/ を ComfyUI/custom_nodes/snapref/ にコピーして再起動。3) snapref_v3.safetensors を ComfyUI/models/loras/ に置く。4) workflows/snapref_v3_two_characters.json を開き、SnapRefノードに各キャラクターの画像を指定して「Two characters」を有効にし、人物タグと場面をプロンプトに書いて実行する。

## 変更履歴

- 2026-12-24: 初回登録
