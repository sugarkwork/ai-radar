---
name: "Gemma-4-12B-Heretic-Abliterated-iMatrix-GGUF"
genre: "model-serving"
url: "https://huggingface.co/culturerevolt/gemma-4-12b-heretic-abliterated-GGUF"
model: "culturerevolt/gemma-4-12b-heretic-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布者は推論・多モーダル能力の維持を説明しているが、この派生版での独立評価は確認できない。配布ページのVRAM推奨値も配布者の目安であり、実機での必要量はコンテキスト長や実行環境に左右される。投稿の「12GBで余裕」は一律には確認できない。"
downloads: 277301
likes: 141
created: "2026-06-05"
updated: "2026-06-05"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mingzi206/status/2123081535914213723"]
fetched_at: "2026-12-24T05:46:35Z"
---

# Gemma-4-12B-Heretic-Abliterated-iMatrix-GGUF

## 出来ること

- Gemma 4 12Bを基にした、複数サイズの量子化GGUFモデルをローカル推論に利用できる。配布ページには拒答を抑えるための重み編集を行った派生版と説明されている。

## 目的・背景

- 配布者は、norm-preserving directional ablationによって拒答経路を取り除き、量子化版ではimportance matrixを使って重みの情報を保つことを意図したと説明している。これらの効果は配布者の説明であり、独立検証済みとは確認できない。

## 収録ファイル

- IQ3_XS（5.27 GB）、IQ4_XS（6.64 GB）、Q4_K_M（7.38 GB）、Q5_K_M（8.55 GB）、Q6_K（9.79 GB）、Q8_0（12.7 GB）のGGUFファイルと、mmproj-f16.gguf（175 MB）が掲載されている。配布者はIQ3_XSを8～12GB、IQ4_XSを12～16GB VRAM向けの目安としている。

## 実行条件

- 配布ページにllama.cpp、Ollama、Docker Model Runner、vLLM等の利用例がある。モデルファイルのサイズだけでは必要なVRAMやメモリを確定できず、コンテキスト長や実行環境によって変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例：`llama-cli -hf culturerevolt/gemma-4-12b-heretic-abliterated-GGUF:Q4_K_M`。Ollamaの例：`ollama run hf.co/culturerevolt/gemma-4-12b-heretic-abliterated-GGUF:Q4_K_M`。実際のコマンドや対応状況は利用するフロントエンドの現行仕様も確認すること。

## 変更履歴

- 2026-12-24: 初回登録
