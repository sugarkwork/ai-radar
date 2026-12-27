---
name: "Inkling-2-Mini-Heretic-GGUF"
genre: "model-serving"
url: "https://huggingface.co/JoaoZaokk/Inkling-2-Mini-Heretic-GGUF"
model: "JoaoZaokk/Inkling-2-Mini-Heretic-GGUF"
license: "apache-2.0"
downloads: 40950
likes: 16
created: "2026-11-21"
updated: "2026-11-22"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2125009025180090389"]
fetched_at: "2026-12-27T18:39:43Z"
---

# Inkling-2-Mini-Heretic-GGUF

## 出来ること

- 配布ページではGGUF量子化モデルとして案内され、llama.cpp、vLLM、Ollamaなどからの起動例を掲載。作者は画像入力を含むvLLMのAPI例も記載している。対応ソフトや機能の実動作はこの確認では検証していない。

## 目的・背景

- ページの説明によると、thinkingmachines/Inkling-2-Miniを基にしたHeretic派生モデル。作者は拒否応答の変化や推論・コーディング評価値、RTX 3090での速度を報告しているが、ここでは作者記載の主張として扱う。

## 収録ファイル

- ページ上の一覧では、UD-Q2_K_XL（9.14 GB）、UD-Q3_K_XL（13.6 GB）、UD-IQ4_XS（15.7 GB）、UD-Q4_K_M（16.6 GB）、UD-Q4_K_XL（17.6 GB）のGGUF量子化ファイルと、DSpark Q8_0（402 MB）、BF16（648 MB）のドラフトファイルを案内。

## 実行条件

- ページにあるllama.cppの案内はmacOS/Linux、Windows向けWinGet、ソースビルド、Dockerを例示。例ではUD-Q4_K_Mを指定し、CUDA向け独自パッチとRTX 3090を使う高速化手順も掲載されている。GPU要件や掲載外の環境での互換性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例では `llama serve -hf JoaoZaokk/Inkling-2-Mini-Heretic-GGUF:UD-Q4_K_M` でサーバー起動、`llama cli -hf JoaoZaokk/Inkling-2-Mini-Heretic-GGUF:UD-Q4_K_M` でCLI実行。作者の高速化手順は独自パッチ適用後にCUDAアーキテクチャ86でビルドし、モデルとDSparkドラフトを指定して起動する流れ。

## 変更履歴

- 2026-12-27: 初回登録
