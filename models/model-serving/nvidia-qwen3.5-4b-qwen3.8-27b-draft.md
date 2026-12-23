---
name: "NVIDIA Qwen3.5-4B-Qwen3.8-27B-Draft"
genre: "model-serving"
url: "https://huggingface.co/nvidia/Qwen3.5-4B-Qwen3.8-27B-Draft"
model: "nvidia/Qwen3.5-4B-Qwen3.8-27B-Draft"
license: "other"
downloads: 3803
likes: 98
created: "2026-11-11"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "NVIDIAは、元モデルの学習データに有害な言語や社会的バイアスが含まれ、出力が有害または不正確になり得ると記載している。用途に応じた安全性の評価・調整が必要。作成日はHugging Face APIの2026-11-11とモデルカードのRelease Date欄の2026-11-17で食い違うため、確定できない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mingzi206/status/2122941383401206180"]
fetched_at: "2026-12-23T16:52:00+00:00"
---

# NVIDIA Qwen3.5-4B-Qwen3.8-27B-Draft

## 出来ること

- NVIDIAの説明では、Qwen3.5-4BがQwen3.8-27Bの候補トークンブロックを提案し、対象モデルがrejection samplingで検証する外部ドラフト方式。カードは、対象モデルの出力分布を保ちながらデコード遅延を減らすと説明している。SPEED-Bench、draft block size 16での平均受理トークン数は、qualitative subsetが5.58、throughput-32k subsetが5.11と報告されている。これはカード記載の評価値で、実環境の速度向上率ではない。

## 目的・背景

- NVIDIAは、Qwen3.8-27Bを提供する開発者・推論提供者向けに、投機的デコードでデコード遅延を減らす用途として説明している。

## 収録ファイル

- モデルカードのファイル一覧には、model.safetensors、tokenizer.json、tokenizer_config.json、config.json、generation_config.json、chat_template.jinjaが掲載されている。重みファイルは約8.41 GBと表示されている。

## 実行条件

- モデルカードは、入力をQwen3.8-27Bのトークナイザーでトークン化し、Qwen3.8-27Bを対象モデルとして使うよう記載している。意図された実行先はNVIDIA Groq 3 LPUとそのランタイム。公開チェックポイントはvLLM、SGLang、TRT-LLMでも読み込めると説明されている。ソフトウェアの必要バージョンや最低メモリ量はカードから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載のvLLM設定では、speculative_configに`"draft_sample_method": "probabilistic"`を指定する。カードによると、vLLMは既定でgreedy方式を使い、掲載された評価値より受理率が低くなる。カードの記載範囲では、具体的な起動コマンドや必要バージョンは確認できない。

## 変更履歴

- 2026-12-23: 初回登録
