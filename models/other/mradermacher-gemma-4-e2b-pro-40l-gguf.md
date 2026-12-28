---
name: "gemma-4-E2B-pro-40L-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/gemma-4-E2B-pro-40L-GGUF"
model: "mradermacher/gemma-4-E2B-pro-40L-GGUF"
license: "gemma"
flags: ["unverified"]
risk_notes: "日本語を含む対応言語の範囲は対象リポジトリの資料で確認できない。量子化ファイルの必要メモリや実行環境ごとの互換性も一律には示されていない。"
downloads: 3530
likes: 3
created: "2026-12-09"
updated: "2026-12-09"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2131055338061205506"]
fetched_at: "2026-12-28T02:37:43.686527+00:00"
---

# gemma-4-E2B-pro-40L-GGUF

## 出来ること

- Gemma 4 E2B-pro-40LをGGUF形式で量子化したモデル群。配布ページにはQ2_KからF16までの複数形式があり、llama.cpp、Ollama、Transformersなどでの利用例が記載されている。

## 目的・背景

- 配布者の説明では、Firworks/gemma-4-E2B-pro-40Lを元にしたstatic量子化版。imatrix量子化版は別リポジトリとして案内されている。

## 収録ファイル

- Q2_K、Q3_K_S、Q3_K_M、Q3_K_L、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_S、Q5_K_M、Q6_K、Q8_0、F16。配布ページ記載のサイズは約3.5〜10.7 GB。

## 実行条件

- 配布ページにはllama.cppを使ったmacOS/Linux、Windows、Dockerでの実行例と、Transformers・Ollama等の利用例がある。実際の必要RAM/VRAMや各ランタイム・バージョンとの互換性は個別環境で確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、llama.cppで `llama serve -hf mradermacher/gemma-4-E2B-pro-40L-GGUF:Q4_K_M` または `llama cli -hf mradermacher/gemma-4-E2B-pro-40L-GGUF:Q4_K_M` を実行する。Ollamaでは `ollama run hf.co/mradermacher/gemma-4-E2B-pro-40L-GGUF:Q4_K_M` の例が示されている。

## 変更履歴

- 2026-12-28: 初回登録
