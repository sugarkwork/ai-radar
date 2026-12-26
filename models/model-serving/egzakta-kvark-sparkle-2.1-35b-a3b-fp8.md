---
name: "Kvark-Sparkle-2.1-35B-A3B-FP8"
genre: "model-serving"
url: "https://huggingface.co/Egzakta/Kvark-Sparkle-2.1-35B-A3B-FP8"
model: "Egzakta/Kvark-Sparkle-2.1-35B-A3B-FP8"
license: "apache-2.0"
downloads: 165
likes: 2
created: "2026-12-07"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136707838827184342"]
fetched_at: "2026-12-26T09:01:23.725839+00:00"
---

# Kvark-Sparkle-2.1-35B-A3B-FP8

## 出来ること

- Egzakta AI Labのモデルカードは、このモデルをvLLMおよびSGLang向けのblock-scaled FP8重み（ディスク上60.2 GB）として案内し、推論サーバーの起動例とサンプリング設定を掲載しています。

## 目的・背景

- カードの記載によると、Qwen/Qwen4-35B-A3B-FP8を基に構成され、Qwenの2026年12月8日版MTP=3 draft headを含みます。投稿者はFP8重み仕様、vLLM・SGLangのサーブ設定、推奨サンプリングを確認できるリンクとして紹介しています。

## 収録ファイル

- Safetensors形式のモデル重み。カードには57B parametersと記載されています。

## 実行条件

- カードはFP8 KV cacheを使う単一の80 GB以上GPUでの利用を案内しています。vLLM例ではmax-model-len 131072、kv-cache-dtype fp8、qwen4 reasoning/tool-call parser、MTP speculative decodingを指定しています。SGLangの起動例も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのvLLM例に従い、vllm serve Egzakta/Kvark-Sparkle-2.1-35B-A3B-FP8 を起動し、必要に応じてカード掲載の長いコンテキスト、FP8 KV cache、qwen4 parser、MTP=3設定を加えます。推奨値は一般用途がtemperature 1.0、top_p 0.95、top_k 20、コーディングエージェントがtemperature 0.6とreasoning_effort=highです。これらは配布者の案内で、ここでは実機動作や性能を独立検証していません。

## 変更履歴

- 2026-12-26: 初回登録
