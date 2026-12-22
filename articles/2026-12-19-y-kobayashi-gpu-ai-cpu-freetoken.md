---
name: "GPUのメモリに収まらない巨大AIを高速化、CPUとメインメモリを活用する「FreeToken」が登場"
genre: "model-serving"
url: "https://xenospectrum.com/freetoken-glm-single-gpu-inference/"
published: "2026-12-19"
author: "Y Kobayashi"
flags: ["unverified"]
risk_notes: "unverified。実用性と再現性は独立に確認していない。速度は研究チームの測定報告であり、長文のコーディング作業全体で同じ高速化が得られるかは不明。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/XenoSpectrumJP/status/2134133670621716619"]
fetched_at: "2026-12-22T13:59:39.592137+00:00"
---

# GPUのメモリに収まらない巨大AIを高速化、CPUとメインメモリを活用する「FreeToken」が登場

## テーマ

- GPUのVRAMに収まらないMoEモデルを、CPU・メインメモリ・GPUで分担して推論するFreeTokenの設計と評価を紹介する記事。

## 著者の主張

- 記事は、GLM-5.2のNVFP4版（433GB）をRTX PRO 6000 Blackwell 96GB、メインメモリ512GiBの環境で動かした研究を紹介。AIME数学問題での平均生成速度はFreeTokenが14.9トークン/秒、llama.cppが7.3トークン/秒。最初のトークンまでの平均時間はそれぞれ7.5秒、7.8秒。CPUでの計算とGPUへの転送を組み合わせる仕組みを解説している。

## 裏取り・注意点

- 論文は単一ワークステーションGPUでのGLM-5.2推論を報告。公式READMEもCPU–GPU共同実行、エキスパートキャッシュ、GLM-5.2対応を説明している。512GiBは実験機の搭載量で最低要件ではない。約2倍という比較は当該数学問題の生成速度に限られる。公式READMEではWindows/Linux向けデスクトップアプリ、CLIの導入方法、Apache-2.0ライセンスを確認。自然言語としての日本語対応は確認できず。実機検証は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://xenospectrum.com/freetoken-glm-single-gpu-inference/ 、研究論文 https://arxiv.org/abs/2608.16157 、公式README https://github.com/FlashML-org/FreeToken

## 変更履歴

- 2026-12-22: 初回登録
