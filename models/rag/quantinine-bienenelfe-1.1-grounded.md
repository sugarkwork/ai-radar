---
name: "Bienenelfe-1.1-Grounded"
genre: "rag"
url: "https://huggingface.co/Quantinine/Bienenelfe-1.1-Grounded"
model: "Quantinine/Bienenelfe-1.1-Grounded"
license: "apache-2.0"
downloads: 122
likes: 1
created: "2026-12-09"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "性能値はQuantinineのモデルカードに掲載された評価結果であり、独立した再現確認は未実施。基盤モデルの公式カードでは公式評価は非量子化モデルをvLLMで提供した場合に限るとされており、このファインチューンの評価条件や結果を同一条件で独立確認したものではない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/quantinine/status/2131008614680969675"]
fetched_at: "2026-12-28T01:18:28Z"
---

# Bienenelfe-1.1-Grounded

## 出来ること

- ドイツ語・英語向けの75BパラメータMoEモデルをベースに、RAGで誤った文書を検出することや、根拠に応じて回答を控えることを狙ったファインチューン。モデルカード掲載のRGB high評価では、誤文書検出率を36.0%から57.7%、正しい文書に対する誤警報率を0.0%から0.7%と報告している。これらは配布者の評価報告で、独立実測ではない。

## 目的・背景

- Quantinineは、Aleph AlphaのBienenelfe-1.1をベースに、幻覚の低減、回答の較正、RAGファクトチェックの改善を目的とした独立コミュニティ製ファインチューンとして説明している。

## 収録ファイル

- FP8/BF16 safetensors形式。モデルカードでは約73 GBと記載。

## 実行条件

- モデルカード記載のvLLM起動例は `aleph-alpha-inference` プラグインを使い、tensor parallel sizeを2に設定する。配布者はFP8/BF16版を公式互換のマルチGPU vLLM向けと説明している。基盤モデル公式カードの目安はメモリ約77.6 GB、最低構成として2×H100 SXM5、2×H200、1×B200または1×B300。

対応言語: ドイツ語、英語（基盤モデル公式カードが記載する対応言語。ファインチューン独自の追加言語対応は確認できない）（出典: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1）
日本語対応: 日本語対応は公式資料で確認できない。基盤モデルの公式カードは対応言語をドイツ語・英語としている。（出典: https://huggingface.co/Aleph-Alpha/Bienenelfe-1.1）

## 使い方

- モデルカードの例では `vllm serve Quantinine/Bienenelfe-1.1-Grounded --served-model-name bienenelfe-1.1-grounded --tensor-parallel-size 2 --trust-remote-code --enable-auto-tool-choice --tool-call-parser kolibri1 --reasoning-parser kolibri1` で起動する。カードにはSGLangの起動例も掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
