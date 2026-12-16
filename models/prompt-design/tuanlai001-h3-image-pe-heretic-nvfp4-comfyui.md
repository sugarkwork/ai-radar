---
name: "MiniMax H3 Image Prompt Enhancer Heretic NVFP4 for ComfyUI"
genre: "prompt-design"
url: "https://huggingface.co/tuanlai001/H3-IMAGE-PE-HERETIC-NVFP4-COMFYUI"
model: "tuanlai001/H3-IMAGE-PE-HERETIC-NVFP4-COMFYUI"
license: "other"
downloads: 46877
likes: 53
created: "2026-11-15"
updated: "2026-12-02"
flags: ["unverified"]
risk_notes: "ライセンスはMiniMax-H3-Image Community License Agreement。利用許諾はEU、英国、韓国、米国を除く地域に限定され、商用売上が年100万米ドルを超える場合やHosted Serviceの提供にはMiniMaxの事前の書面承認が必要。作者は拒否が約100件中10件残ると報告しており、拒否がなくなるわけではない。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/guozi_ai/status/2132794368511877511"]
fetched_at: "2026-12-16T14:39:38Z"
---

# MiniMax H3 Image Prompt Enhancer Heretic NVFP4 for ComfyUI

## 出来ること

- 短いユーザープロンプトを、画像生成向けの長く構造化された説明文へ書き換えるMiniMax-H3-ImageのPrompt Enhancerを、ComfyUIで読み込むための単一NVFP4チェックポイント。カードの説明では拒否動作を弱める処理を施した版とされる。作者の評価ではテスト100件中10件が拒否された。

## 目的・背景

- 作者は、上流のPrompt EnhancerがModelOpt NVFP4形式で、Transformersでは事前量子化済みチェックポイントとして読み込めないため、拒否動作のアブレーションとComfyUI向けNVFP4レイアウトへの再量子化を行ったと説明している。拒否数とKL divergenceの探索で拒否10件以下かつKL 0.07以下を満たす点は見つからず、掲載版は最終探索の試行から手動選択した近似点とのこと。これらの作成・評価内容はモデル作者の記述であり、独立検証ではない。

## 収録ファイル

- モデルカード記載では、17.92 GBの単一`.safetensors`ファイル。形式はNVFP4（E2M1、group size 16）。カードは単一ファイルで、indexやshard listなど他の分割ファイルは不要としている。

## 実行条件

- NVFP4および`comfy_quant` / `MixedPrecisionOps`に対応したComfyUIビルドが必要。古いビルドでは誤った読み込みになる可能性があると作者は注意している。FP4 tensor cores対応GPUがあれば高速化され、非対応GPUでもロードは可能だが、オンザフライのdequantizationにより低速になるとの説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. 配布ファイルを`ComfyUI/models/text_encoders/`に置く。カード記載のファイル名例は`minimax-h3-image-pe-t2i-abliterated-nvfp4.safetensors`。2. ComfyUIでLoad Clipノードを追加し、このモデルを選択する。3. clipノードをGenerate Textノードに接続し、`thinking`をtrueにする。作者によると、thinkingがfalseだと空出力になる場合があり、空出力が続く場合は`max_length`を増やす（作者の設定例は16384）。実用・再現性は独立確認していない。

## 変更履歴

- 2026-12-16: 初回登録
