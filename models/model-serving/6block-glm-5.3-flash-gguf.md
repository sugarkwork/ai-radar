---
name: "6block/GLM-5.3-Flash-GGUF"
genre: "model-serving"
url: "https://huggingface.co/6block/GLM-5.3-Flash-GGUF"
model: "6block/GLM-5.3-Flash-GGUF"
license: "mit"
downloads: 1014
likes: 6
created: "2026-08-27"
updated: "2026-08-28"
flags: ["unverified"]
risk_notes: "実機での推論・再現性は未確認。カード記載のPPL値は投稿者による測定報告で、7×H100 80GB、wikitext-2、n_ctx=512、12 chunksの条件に限られ、独立実測ではない。カードは利用可能なファイルサイズをIQ1_M 70.7 GB、IQ2_XS 92.1 GB、IQ3_XXS 121 GB、IQ4_XS 167 GBと表示しているため、投稿の「本地可跑」は使用環境により異なる。READMEの言語欄は英語・中国語だが、モデルの日本語対応可否は確認できない。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:11:45Z"
---

# 6block/GLM-5.3-Flash-GGUF

## 出来ること

- GLM-5.3-Flashをllama.cpp対応のGGUF形式で利用できる。モデルカードは総パラメータ320B・活性18B、最大コンテキスト長1Mと説明している。カード記載の量子化版はIQ1_M、IQ2_XS、IQ3_XXS、IQ4_XSで、各版は15個のシャードに分割されている。

## 目的・背景

- 配布者6blockは公式BF16重みを量子化し、各量子化版にimatrix校正を行ったと説明している。カードのPPL表は、wikitext-2・n_ctx=512・12 chunks・7×H100 80GBでの投稿者測定として提示されており、カード自身が他リポジトリのPPL値との直接比較を避けるよう注記している。

## 収録ファイル

- モデルカードはIQ1_M（70.7 GB）、IQ2_XS（92.1 GB）、IQ3_XXS（121 GB）、IQ4_XS（167 GB）を掲示。各量子化版は15シャードで、利用時は全シャードを同じディレクトリに置き、最初のシャードを指定する手順が記載されている。

## 実行条件

- カードはmacOS・Linuxでのインストールスクリプト、Windowsでのwinget、ソースビルド、Dockerの手順を掲載し、llama.cppでの利用を案内している。大きなファイルサイズが示されているため、必要なディスク容量・メモリ・VRAMは選ぶ量子化版と環境に応じて確保する。カードは初回はコンテキスト長指定を省き、-nglを手動指定しないよう説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の例：llama.cppを導入し、サーバーなら `llama serve -hf 6block/GLM-5.3-Flash-GGUF:IQ1_M`、CLIなら `llama cli -hf 6block/GLM-5.3-Flash-GGUF:IQ1_M` を実行する。直接ファイルを指定する場合は、15個のシャードを同じディレクトリに置き、例として `llama-cli -m GLM-5.3-Flash-IQ4_XS-00001-of-00015.gguf` のように先頭シャードを指定する。カードは初回起動時に `-c` と `-ngl` を指定しないよう記載している。

## 変更履歴

- 2026-12-19: 初回登録
