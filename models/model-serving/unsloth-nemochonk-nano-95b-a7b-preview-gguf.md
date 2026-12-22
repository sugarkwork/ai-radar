---
name: "NemoChonk Nano 95B A7B Preview GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF"
model: "unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "カードに掲載された速度や精度は配布者側の報告で、独立検証は未確認。FP8版の推奨GPU仕様とGGUF各量子化版の必要メモリは異なり、実行時の総メモリ要件は設定に依存する。"
downloads: 2414194
likes: 368
created: "2026-12-18"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134456771032850675"]
fetched_at: "2026-12-21T13:16:15Z"
---

# NemoChonk Nano 95B A7B Preview GGUF

## 出来ること

- テキスト・画像を入力し、テキストを生成するMoEモデルのGGUF量子化配布。カードではチャット、コード生成、要約、翻訳、長文処理を想定。推論強度はLow・High・Maxの3段階で、既定はHigh。

## 目的・背景

- Mistral 5 Nano Previewをローカル推論向けに量子化した配布物。カード記載では総95.2B、アクティブ6.7Bパラメータ、コンテキスト上限100万トークン。推論強度で応答時間と推論の深さを調整する設計。

## 収録ファイル

- カードにはUD-IQ2_XXS（26.8 GB）、UD-Q2_K_XL（38.3 GB）、UD-IQ3_XXS（41.4 GB）、UD-Q3_K_XL（49.9 GB）、UD-Q4_K_XL（53.4 GB）、UD-Q8_K_XL（58 GB）を掲載。MTP用にQ8_0（3.53 GB）とBF16（5.11 GB）も掲載されている。

## 実行条件

- カードはllama.cpp、Ollama、Docker Model Runnerなどの手順を案内。元モデルのFP8仕様にはH100またはH200を1基と記載。GGUFの必要メモリは量子化方式、コンテキスト長、オフロード設定で変動する。商用利用にはライセンス条件が適用され、Model-as-a-Service事業や年間売上10億米ドル超の組織での利用には別契約が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対応するllama.cppを用意し、カードの例に従って `llama serve -hf unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF:UD-Q4_K_XL` を実行する。推奨サンプリングは `temperature=1.0`、`top_p=1.0`、`min_p=0.005`。低遅延用途にはLow、複雑な多段階処理にはMaxを選ぶことを配布カードは推奨している。

## 変更履歴

- 2026-12-22: 初回登録
