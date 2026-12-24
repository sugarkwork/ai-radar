---
name: "NVIDIA Llama-3.2-1B-Qwen3.8-27B-Draft"
genre: "model-serving"
url: "https://huggingface.co/nvidia/Llama-3.2-1B-Qwen3.8-27B-Draft"
model: "nvidia/Llama-3.2-1B-Qwen3.8-27B-Draft"
license: "other"
downloads: 3030
likes: 2
created: "2026-11-11"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "NVIDIAの評価では、draft長16で平均3.42 tokens/verification step。MTP headはライブ測定、単体draftはライブMTP実行で生成した系列を使ったオフライン評価であり、実運用の速度向上を示す独立した実測ではない。モデルカードはvLLMとNVIDIA Blackwellを記載する一方、NVIDIA技術記事はGroq 3 LPX Runtimeを想定している。投稿記載のSGLangおよびTensorRT-LLM対応は、このモデルカードでは確認できない。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123091364590076333"]
fetched_at: "2026-12-24T08:31:42.036438+00:00"
---

# NVIDIA Llama-3.2-1B-Qwen3.8-27B-Draft

## 出来ること

- Qwen3.8-27Bが検証する候補トークン列を提案する、独立して動作するdraftモデル。対象モデルとトークナイザー・語彙を共有し、rejection samplingで候補を検証する。NVIDIAは、この方式が出力分布を変えずにデコード遅延を減らす設計だと説明している。

## 目的・背景

- 大規模な対象モデルのデコードで、draftが複数トークンを提案し、対象モデルがまとめて検証する speculative decoding に使う。対象モデルのhidden statesを必要としない独立モデルとして学習されており、draftとtargetを別ハードウェアに配置する構成を想定する。

## 収録ファイル

- Hugging Face上のNVIDIA公式モデルチェックポイント。Llama-3.2-1Bを基に語彙をQwen3.8-27Bに合わせたモデルで、公式カード記載のパラメータ数は1.48B。

## 実行条件

- モデルカード記載の対応ランタイムはvLLM、対応ハードウェアはNVIDIA Blackwell。NVIDIAの技術記事ではGroq 3 LPX Runtimeを想定用途としている。投稿が挙げるSGLangおよびTensorRT-LLMは、このモデルカードからは確認できない。利用条件はNVIDIA Open Model Agreementに加え、基盤のLlama-3.2-1BにはLlama 3.2 Community Licenseが適用されると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 学習手順では、draftのembeddingを対象モデルの語彙サイズに作り直し、両トークナイザーで同一表記のトークンのembeddingを移植する。残りの行を初期化し、出力headと特殊トークンIDも対象語彙に合わせた後、対象モデルの出力確率に対するdistillationでdraftを整合させる。NVIDIAはLlama draftの例としてTVDとcross entropyを組み合わせ、sequence length 12,288、effective batch 16、learning rate 5e-5、2 epochsを記載している。

## 変更履歴

- 2026-12-24: 初回登録
