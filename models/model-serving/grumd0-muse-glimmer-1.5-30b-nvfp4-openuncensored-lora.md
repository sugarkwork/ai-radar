---
name: "Muse-Glimmer-1.5-30B-NVFP4-OpenUncensored-LoRA"
genre: "model-serving"
url: "https://huggingface.co/grumd0/Muse-Glimmer-1.5-30B-NVFP4-OpenUncensored-LoRA"
model: "grumd0/Muse-Glimmer-1.5-30B-NVFP4-OpenUncensored-LoRA"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカード本文は直接取得できなかった。rank-1、7.5 MB、編集対象層と効果は転載された作者説明に基づき、直接照合できていない。対応ランタイムの版と具体的な起動条件も未確認。"
downloads: 100
likes: 6
created: "2026-12-21"
updated: "2026-12-21"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135340585355513981"]
fetched_at: "2026-12-22T12:52:14Z"
---

# Muse-Glimmer-1.5-30B-NVFP4-OpenUncensored-LoRA

## 出来ること

- Muse Glimmer 1.5 30B NVFP4向けのLoRAアダプター。Hugging Faceの一覧では画像・テキスト入力からテキストを生成するモデルとして分類されている。作者説明の転載では、推論時にOpenUncensored由来の変更を適用する用途とされる。

## 目的・背景

- 作者説明の転載によると、NVFP4のベース重みを維持しながらLoRAで変更を適用する設計。品質維持の程度は独立に確認できていない。

## 収録ファイル

- 作者説明の転載では7.5 MBのrank-1 PEFT LoRA。モデルカードの転載にはsafetensorsの表記がある。ファイル一覧の直接取得は未確認。

## 実行条件

- 対象ベースはmeta-models/Muse-Glimmer-1.5-30B-NVFP4。Metaの資料はNVFP4向けにNVIDIA BlackwellとvLLMまたはSGLangを挙げている。アダプター固有の互換性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の投稿転載ではvLLMのLoRA読み込み機能を使う例が示されている。対象アダプターを指定する構成。最新mainや別PRの必要性はモデルカードで確認できていない。

## 変更履歴

- 2026-12-22: 初回登録
