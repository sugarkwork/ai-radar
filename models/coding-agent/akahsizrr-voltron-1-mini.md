---
name: "Voltron-1 Mini"
genre: "coding-agent"
url: "https://huggingface.co/Akahsizrr/voltron-1-mini"
model: "Akahsizrr/voltron-1-mini"
license: "other"
flags: ["unverified"]
risk_notes: "ベンチマーク値は配布者が単一のH100級GPUと記載プロトコルで測定したもの。独立検証ではなく、LiveCodeBenchの差には配布者自身が標準誤差を記載している。対応言語の具体的な一覧と日本語対応は明記されていない。ライセンス表示はページ上部が「other」、モデルカード本文が「LFM Open License」と異なるため、利用条件はライセンス原文で要確認。"
downloads: 565
likes: 36
created: "2026-11-13"
updated: "2026-11-14"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124552237678469142"]
fetched_at: "2026-12-27T03:41:23.335006+00:00"
---

# Voltron-1 Mini

## 出来ること

- 配布元は、チャット、コード生成、競技プログラミング形式の問題、数学・複数段階の推論、制約付き指示への追従を用途として挙げている。

## 目的・背景

- 配布元の説明では、Liquid AIのLFM3-1.7Bを基にした1.73Bパラメータのモデルで、同じアーキテクチャ、トークナイザー、チャット形式を維持しつつ、コード・数学推論・指示追従を強化する目的。ベンチマークは配布者による測定値で、独立実測ではない。

## 収録ファイル

- モデルカードはBF16 safetensorsの重みを記載。評価用の生成結果や採点出力もeval/以下にあるとしている。

## 実行条件

- モデルカードにはvLLM、Transformers、llama.cppでの利用方法が掲載されている。Transformers例はbfloat16とdevice_map="auto"を指定。GGUF変換はllama.cppのconvert_hf_to_gguf.pyを使う手順。必要GPUメモリや具体的な対応GPU一覧は記載を確認できず、「消費者向けGPUで実行可能」という投稿の主張は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのvLLM例は `pip install vllm` の後、`vllm serve Akahsizrr/voltron-1-mini` でサーバーを起動し、OpenAI互換クライアントから `http://localhost:8000/v1` に接続する。Transformersの読み込み例と、llama.cpp用GGUF変換の案内も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
