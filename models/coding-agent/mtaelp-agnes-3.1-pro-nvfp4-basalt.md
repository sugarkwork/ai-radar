---
name: "Agnes 3.1 Pro NVFP4 for Basalt"
genre: "coding-agent"
url: "https://huggingface.co/mtaelp/Agnes-3.1-Pro-NVFP4-Basalt"
model: "mtaelp/Agnes-3.1-Pro-NVFP4-Basalt"
license: "other"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルメタデータはlicenseをotherとする一方、モデルカード本文はQwen Community License 1.0と記載している。利用条件は同ライセンス本文と配布ファイルを確認すること。速度・精度値は配布者の記載であり、StandardとLoopDedupは異なるBasaltビルドで測定されている。"
downloads: 0
likes: 5
created: "2026-12-31"
updated: "2027-01-01"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139293124132278627"]
fetched_at: "2027-01-02T10:27:11.211784+00:00"
---

# Agnes 3.1 Pro NVFP4 for Basalt

## 出来ること

- Agnes-AI/Agnes-3.1-ProをBasalt向けにNVFP4化した非公式モデル。作者はvisionとdraft layerを含むと説明している。Standard版と、ループ層の重複を除いて再利用するLoopDedup版が掲載されている。

## 目的・背景

- 大規模な元モデルをBasaltで扱うための変換配布。作者の説明では、Agnesの20〜23層は3回ループし、LoopDedup版は重複コピーを除いて同じ重みを再利用する。作者掲載の測定では、LoopDedup版はVRAMにより多く収まり、書き出し速度が18〜34%高いとしている。速度・精度の数値は配布者の測定報告であり、独立確認はされていない。

## 収録ファイル

- モデルカード記載のStandard版 `Agnes-3.1-Pro-NVFP4.basalt`（144 GB）とLoopDedup版 `Agnes-3.1-Pro-NVFP4-LoopDedup.basalt`（133 GB）。Standard版はexpert profile `qwen4exp-56x512.prof`も案内されている。カード記載の構成は、NVFP4 experts、Q8_0 Engram表、mixed形式のdense層など、GGUF projectorのvision tower、Qwen3.8-Flash-Next由来のdraft layer。

## 実行条件

- Basaltが必要。モデルカード記載の測定機はRyzen 7 7800X3D、RAM 160 GB、RTX 5090 32 GBで、追加GPUを使う場合はRTX 5090とRTX 3090の構成例を掲載。RTX 50とRTX 30の組み合わせではBasaltを `-DPEER_AMPERE=ON` でビルドするよう案内されている。モデルファイル自体は大きく、Standard版144 GB、LoopDedup版133 GB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの案内では、Standard版は `hf download mtaelp/Agnes-3.1-Pro-NVFP4-Basalt Agnes-3.1-Pro-NVFP4.basalt qwen4exp-56x512.prof --local-dir models` で取得し、`bin/basalt serve --model models/Agnes-3.1-Pro-NVFP4.basalt --expert-profile models/qwen4exp-56x512.prof --kv int8 --ple-io direct --max-context 131072` で起動する。LoopDedup版は同カード記載の別ダウンロード手順または `tools/dedup_looped_layers.py` を使う手順がある。実行手順は記載内容の転記で、動作確認はしていない。

## 変更履歴

- 2027-01-02: 初回登録
