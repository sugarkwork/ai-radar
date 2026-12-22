---
name: "Qwen4-35B-A3B Tegiwa-JA uncensored NVFP4 (Basalt)"
genre: "model-serving"
url: "https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4-Basalt"
model: "rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4-Basalt"
license: "apache-2.0"
downloads: 3331
likes: 1
created: "2026-12-12"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "投稿本文では大きさを63.8 GBとしていますが、配布元カードのファイル表記は34.4 GBです。表記の差の理由は確認できていません。性能・品質の評価値は配布者による報告で、独立検証ではありません。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2135006802190516451"]
fetched_at: "2026-12-21T20:44:13+00:00"
---

# Qwen4-35B-A3B Tegiwa-JA uncensored NVFP4 (Basalt)

## 出来ること

- 配布者の説明では、Qwen4-35B-A3Bを基に拒否方向の編集とLoRA追加学習を行ったモデルを、Basalt向けNVFP4パックとして配布しています。日本語回答への外国語混入や思考トークン数の低減、元モデルが拒否する依頼への応答を特徴として挙げています。評価結果は作者報告であり、BigCodeBench-Hard、IFEval、HLEのスコア等は元モデルとの差を示せなかったとカードに記載されています。

## 目的・背景

- Basalt上で利用するQwen4-35B-A3B派生モデルです。カード記載の作成手順は、活性化統計の収集、エキスパートのGPTQ NVFP4量子化、その他の層のint8量子化、出力層とhyper-connectionの量子化およびDFlash 2ドラフトの追加、重複テンソルの統合です。統計収集には3,000会話を使用したと配布者が説明しています。

## 収録ファイル

- カードのファイル表では `Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4.basalt` をNVFP4重み、34.4 GBとしています。投稿本文の63.8 GBとは一致しません。

## 実行条件

- 配布者の使用例はRTX 5090 1枚、Basalt v0.7.1です。Basalt公式READMEはNVIDIA Blackwell GPU、対応OSとしてLinux x86-64またはWindows 10 1903以降のx64等、NVIDIA R580系以降のドライバーとCUDA 13 toolkit（またはcuBLAS package）を挙げています。必要なシステムRAM量はモデルや実行設定に依存し、公式READMEは専門家重みのうちVRAMに収まらない分を保持できるRAMが必要としています。

対応言語: 日本語、英語（モデルカードの言語メタデータに基づく。個別機能・設定ごとの対応範囲は明示されていない）（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4-Basalt/blob/main/README_ja.md）
日本語対応: 日本語の応答を想定した学習・評価について配布者の説明がある。日本語回答への外国語混入を評価したと報告。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4-Basalt/blob/main/README_ja.md）

## 使い方

- 配布者のモデルカード記載手順：

```sh
hf download rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4-Basalt --local-dir tegiwa-basalt
basalt serve tegiwa-basalt/Qwen4-35B-A3B-Tegiwa-JA-uncensored-NVFP4.basalt \
  --max-context 262144 --kv int8 --ple-io ram --vision dynamic --max-running 4 --drafter mtp
```

配布者は上記設定で短い質問とテスト画像の色の回答を確認したと記載しています。この報告は独立実測ではありません。

## 変更履歴

- 2026-12-22: 初回登録
