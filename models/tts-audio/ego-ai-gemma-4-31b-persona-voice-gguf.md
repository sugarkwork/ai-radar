---
name: "Gemma-4-31B-Persona-Voice-GGUF"
genre: "tts-audio"
url: "https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF"
model: "ego-ai/Gemma-4-31B-Persona-Voice-GGUF"
license: "apache-2.0"
downloads: 379346
likes: 528
created: "2026-12-10"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "モデルカードでは対象モデルを英語の音声会話向けと説明しています。作者が記載した比較結果・速度・メモリ値は独立検証済みの結果ではありません。GGUFモデルとエンジンはApache-2.0とされていますが、open-cascadeの既定Breeze音声は研究・非商用条件です。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2132099381322989971"]
fetched_at: "2026-12-27T02:19:39.172330+00:00"
---

# Gemma-4-31B-Persona-Voice-GGUF

## 出来ること

- 短い音声会話の返答向けに微調整されたGemma 4 31BのGGUF量子化版。モデル単体はテキスト生成モデルで、音声入出力を含む通話にはopen-cascade等の別コンポーネントを組み合わせる構成です。モデルカードは用途を「Spoken talk only. English. Made for phone-call talk. Chat only, no tools.」と説明しています。

## 目的・背景

- 作者は、ローカルで動作する音声会話スタックの返答モデルとして公開しています。カードには比較試験や速度の数値がありますが、これらは作者の報告であり、この登録で独立再測定した結果ではありません。

## 収録ファイル

- IQ4_XS (16.7 GB)、Q4_K_M (18.7 GB)、Q5_K_M (21.8 GB)、Q6_K (25.2 GB)、Q8_0 (32.6 GB)のGGUFファイルを掲載。カードには利用エンジン、作者記載のメモリ目安もあります。

## 実行条件

- カード掲載の例ではllama.cpp、LM Studio、OllamaでGGUFを利用できます。作者はQ4_K_Mについて16kコンテキスト時に20.6 GiBのGPUメモリを記載し、24 GB GPU向けの選択肢として案内しています。実行環境全体の要件は利用する音声スタックや設定にも依存します。

対応言語: モデルカードが明記する利用言語は英語。用途は音声会話の返答であり、音声認識・音声合成の対応言語は別コンポーネントに依存する。（出典: https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF）
日本語対応: モデルカードの説明上、この微調整モデルの音声会話向け返答は英語。日本語対応の明記は確認できない。（出典: https://huggingface.co/ego-ai/Gemma-4-31B-Persona-Voice-GGUF）

## 使い方

- llama.cppの例: `llama-server --hf-repo ego-ai/Gemma-4-31B-Persona-Voice-GGUF --hf-file Gemma-4-31B-Persona-Voice-Q4_K_M.gguf --jinja --reasoning off -ngl 999 -fa on -c 16384 --alias call --host 127.0.0.1 --port 8090`。カードはthinkingを無効化し、temperature 0.9を使う設定を案内しています。音声通話では、同カードが案内するopen-cascadeに接続します。

## 変更履歴

- 2026-12-27: 初回登録
