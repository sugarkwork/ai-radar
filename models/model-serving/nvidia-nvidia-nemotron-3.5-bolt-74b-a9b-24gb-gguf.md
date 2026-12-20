---
name: "NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB GGUF"
genre: "model-serving"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF"
model: "nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF"
license: "other"
downloads: 178173
likes: 160
created: "2026-10-07"
updated: "2026-10-15"
flags: []
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122118210568773861"]
fetched_at: "2026-12-20T03:27:23Z"
---

# NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB GGUF

## 出来ること

- NVIDIAのモデルカードによると、テキスト・画像・動画を入力してテキストを出力する74Bパラメータ（9B active）の視覚言語モデル。ローカルのエージェント用途、ツール呼び出し、ウェブ閲覧、ターミナル操作向けと説明されている。ネイティブ2-bit量子化のGGUFで、最大コンテキスト長は最大256K tokens。これらの用途や性能の説明は配布者NVIDIAによるもので、独立評価ではない。

## 目的・背景

- NVIDIAは、日常的なエージェントタスクをローカルで実行し、メモリ使用量あたりの速度と能力のバランスを目指したモデルと説明している。

## 収録ファイル

- モデルカードのQuick Startでは、`NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB.gguf` と画像・動画処理用の `mmproj-NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB.gguf` を配布対象としている。投機的デコード用の別モデル `NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-LiLiCorr.gguf` も別リポジトリから取得する手順がある。

## 実行条件

- 公式カードのllama.cppレシピでは、RTX Spark 64GBまたはVRAM 32GB以上のRTX GPU向けに28GB recipe・65,536-token context、RTX Spark 128GBまたはVRAM 48GB以上のRTX GPU向けに32GB recipe・262,144-token contextを案内している。別のSoftware Integration欄では対応OSをWindows/Linux、GPU世代をNVIDIA Ada Lovelace/Blackwellとしている。GPU/設定によって必要メモリが異なるため、名称にある24GBだけで任意の設定が動作するとは判断できない。

対応言語: モデルカードに列挙された対応言語は英語、フランス語、スペイン語、イタリア語、ドイツ語、日本語、ヒンディー語、韓国語、ブラジルポルトガル語、中国語。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF）
日本語対応: モデルカードは日本語を対応言語として明記している。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF）

## 使い方

- 公式Quick Startの手順例：`export MODEL_DIR="$PWD/models/nemotron-bolt"` を設定し、`hf download nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB.gguf mmproj-NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB.gguf --local-dir "$MODEL_DIR"` でモデルとmmprojを取得する。続けてllama.cpp用の公式レシピを選ぶ。ここでは実際のダウンロードや推論は行っていない。

## 変更履歴

- 2026-12-20: 初回登録
