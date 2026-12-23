---
name: "Mistral 5 Architecture Notes"
genre: "article"
url: "https://x.com/i/article/2133689806500581376"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/rasbt/status/2133918364170965102"]
fetched_at: "2026-12-23T10:42:47.714915+00:00"
---

# Mistral 5 Architecture Notes

## テーマ

- Sebastian Raschka が Mistral 5 Flash・Nano の構造を図解し、DGX Spark 上の Nano と Qwen4 の推論速度・メモリ使用量を比較する記事。

## 著者の主張

- 著者は sparse MQA、Gated DeltaProduct、Shortcut Latent MoE の構造を説明する。Nano の測定では llama.cpp とテキスト専用 GGUF を使用し、生成速度は約22 tokens/sと報告している。

## 裏取り・注意点

- 作者サイトの同名記事で構造説明と測定表を確認した。著者の測定は8,192トークンのコンテキスト、FP16 KVキャッシュ、投機的デコードなし。Nano は各入力長でウォームアップ後1回、Qwen4 は6回の中央値で、llama.cpp のビルドも異なる。比較結果は著者の報告であり、独立再測定は未実施。X本文は直接取得できず、作者サイトと投稿転載で内容の一致を確認した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者サイト https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html （2026-12-18公開）。対象X記事 https://x.com/i/article/2133689806500581376

## 変更履歴

- 2026-12-23: 初回登録
