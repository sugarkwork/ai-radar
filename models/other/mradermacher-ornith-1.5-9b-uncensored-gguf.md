---
name: "Ornith-1.5-9B-uncensored-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/Ornith-1.5-9B-uncensored-GGUF"
model: "mradermacher/Ornith-1.5-9B-uncensored-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "「uncensored」は配布者による名称・説明であり、拒否動作や性能は独立検証していない。投稿にある「完全無料」「カード不要」「無審査」について、このモデル配布ページは確認根拠にならない。投稿のFP8説明も対象配布物の量子化一覧と一致せず、同一覧はQ2_K〜Q8_0、F16を掲載。料金、カード要否、実運用上の性能は不明。"
downloads: 2332311
likes: 310
created: "2026-08-20"
updated: "2026-11-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:09:00.471901+00:00"
---

# Ornith-1.5-9B-uncensored-GGUF

## 出来ること

- Ornith-1.5-9Bを基にした9B GGUF量子化モデル。対象のHugging Faceページには複数の量子化形式と、llama.cpp、Ollama、Docker Model Runner、Lemonadeを使う実行手順が掲載されている。配布ページはモデル名に「uncensored」を含むが、拒否動作や特定内容への応答性は独立に確認されていない。

## 目的・背景

- 元投稿はローカル実行できる無審査モデルの一つとして紹介。公式のOrnith-1.5モデルカードによると、基盤モデルは推論・コーディング・エージェント用途を掲げる9B密モデルで、画像入力の例とツール呼び出し設定も掲載されている。これらは公式説明であり、このGGUF配布物で個別に実測した結果ではない。

## 収録ファイル

- 配布ページにQ2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、Q8_0、F16のGGUFが掲載されている。表示サイズは3.83 GB〜17.9 GB。対象ページの一覧にFP8は見当たらない。

## 実行条件

- 配布ページはllama.cppで `llama serve -hf mradermacher/Ornith-1.5-9B-uncensored-GGUF:Q4_K_M` または `llama cli -hf mradermacher/Ornith-1.5-9B-uncensored-GGUF:Q4_K_M` を実行する例を掲載。Ollamaでは `ollama run hf.co/mradermacher/Ornith-1.5-9B-uncensored-GGUF:Q4_K_M` の例がある。基盤モデル公式カードはvLLM 0.19.1以上、SGLang 0.5.9以上、Transformers 5.8.1以上を記載。ハードウェア要件は対象GGUFの全構成について明記されていない。

対応言語: 不明。対象配布ページおよび確認した基盤モデル資料から、利用者向け自然言語の対応範囲を特定できなかった。（出典: https://huggingface.co/ornith-ai/Ornith-1.5-9B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 例としてllama.cppを導入し、Q4_K_Mを指定して `llama serve -hf mradermacher/Ornith-1.5-9B-uncensored-GGUF:Q4_K_M` を起動する。CLIで直接使う場合は `llama cli -hf mradermacher/Ornith-1.5-9B-uncensored-GGUF:Q4_K_M`。Ollama利用例は `ollama run hf.co/mradermacher/Ornith-1.5-9B-uncensored-GGUF:Q4_K_M`。記載は配布ページ上の手順で、実行結果は未検証。

## 変更履歴

- 2026-12-15: 初回登録
