---
name: "primitive-ai/Ling-3.2-air-NVFP4A16"
genre: "model-serving"
url: "https://huggingface.co/primitive-ai/Ling-3.2-air-NVFP4A16"
model: "primitive-ai/Ling-3.2-air-NVFP4A16"
license: "mit"
downloads: 611
likes: 5
created: "2026-11-23"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "投稿の速度値について、vLLMの版、測定方法、入力・出力条件などの詳細は投稿と公式モデルカードから確認できず、再現性は未確認。公式モデルカードが示す単一RTX PRO 6000 Blackwellでの測定値は別環境の参考値であり、投稿の値を裏付けるものではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Tono_Ken3/status/2125010074125091219"]
fetched_at: "2026-12-15T08:40:24.036473+00:00"
---

# primitive-ai/Ling-3.2-air-NVFP4A16

## 出来ること

- Ling-3.2-airを基に、MoE層のルーティング対象エキスパート重みをNVFP4、活性値をBF16とし、その他の記載対象テンソルをBF16にしたモデル。公式モデルカードは、vLLM OpenAI互換サーバーでの起動例を掲載している。

## 目的・背景

- 公式モデルカードによると、量子化版のサイズは約77.9 GBで、元のFP8版約129.3 GBより小さい。作者は単一96 GB GPUでの実行を目的とした構成として説明している。投稿者は8基のRTX Pro 2000 Blackwellでの速度を報告しているが、その測定は独立確認されていない。

## 収録ファイル

- Safetensors形式。公式モデルカードでは、チェックポイントはcompressed-tensors形式で、`config.json`に量子化設定があると説明されている。モデルカードの記述では、ルーティング対象エキスパートとMTP層の重みがNVFP4、活性値がBF16で、注意機構・共有エキスパート・密なMLP・ルーター等はBF16。MITライセンスと記載。

## 実行条件

- 公式モデルカードの起動例はDocker上のvLLM nightlyイメージ、`--trust-remote-code`、最大系列長32768、GPUメモリ使用率0.92を指定する。モデルカード記載の測定環境は単一RTX PRO 6000 Blackwell（96 GB）。投稿者の8基のRTX Pro 2000 Blackwell環境の実用条件・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカード掲載の例: `hf download primitive-ai/Ling-3.2-air-NVFP4A16 --local-dir ./Ling-3.2-air-NVFP4A16`で取得し、vLLM公式nightlyコンテナを使ってモデルを起動する。例には`--model /models/Ling-3.2-air-NVFP4A16 --trust-remote-code --max-model-len 32768 --gpu-memory-utilization 0.92 --reasoning-parser ling3 --enable-auto-tool-choice --tool-call-parser ling3`が含まれる。起動例の記載を要約したもので、ここでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
