---
name: "Mynah-4B"
genre: "prompt-other"
url: "https://huggingface.co/BuildWithAdrian/Mynah-4B"
model: "BuildWithAdrian/Mynah-4B"
license: "apache-2.0"
downloads: 147
likes: 3
created: "2026-12-13"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "評価結果は作者によるもので、独立に再測定していない。公式評価表では実投稿を選んだ割合が投稿54.9%、返信54.1%、引用投稿63.3%と記載されており、元投稿の56.3%とは一致しない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132486518149358000"]
fetched_at: "2026-12-26T15:42:49Z"
---

# Mynah-4B

## 出来ること

- X向けの新規投稿、返信、引用投稿の文案を生成する。例文を与えて文体を合わせる使い方も、公式使用ガイドに記載されている。

## 目的・背景

- 作者は、投稿に不要な説明や締めくくりを足しがちな一般的なLLMへの対策として、Qwen3.5-4BをXの投稿・返信から作った3.6万件超の例でファインチューニングしたと説明している。公式評価表では、投稿・返信・引用投稿で判定者が実投稿を選んだ割合をそれぞれ54.9%、54.1%、63.3%と報告。作者による評価で、独立検証ではない。

## 収録ファイル

- 公式使用ガイドでは、bf16 safetensors版（約9.3 GB）、GGUF Q8_0（約4.6 GB）・Q4_K_M（約2.8 GB）、Mac向けMLX 8-bit（約4.5 GB）・4-bit（約2.4 GB）を案内している。

## 実行条件

- 公式ガイドはQ4_K_Mをメモリ8 GBのノートPC向けとして案内。Transformers、vLLM、llama.cpp、Ollama、LM Studio、MLXの実行方法を掲載している。ガイド記載のテスト環境はTransformers 5.26とtorch 2.15、vLLM 0.35.0（RTX 5090）、LM Studioのllama.cpp engine 2.86.1およびMLX engine 1.16.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ガイドの基本設定はtemperature 1.0、top-p 0.95、top-k 0、min-p 0、repetition penalty 1.0、max new tokens 300、thinking off。チャットテンプレートを使いsystem messageとuser messageを渡す。GGUF版は `ollama run hf.co/BuildWithAdrian/Mynah-4B-GGUF:Q8_0` またはガイド掲載のllama.cppコマンドで起動できる。モデルカードは英語のモデルとして記載している。

## 変更履歴

- 2026-12-26: 初回登録
