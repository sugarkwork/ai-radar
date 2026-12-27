---
name: "gpt-oss-120b"
genre: "other"
url: "https://huggingface.co/openai/gpt-oss-120b"
model: "openai/gpt-oss-120b"
license: "apache-2.0"
downloads: 1415836
likes: 5550
created: "2025-08-04"
updated: "2025-08-26"
flags: ["unverified"]
risk_notes: "投稿者は自身の環境で動作したと報告しているが、独立実測ではない。公式カードは単一80GB GPUでの利用を想定しており、16GB GPU 2枚構成での動作や性能は公式資料では確認できない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:03:39.409005+00:00"
---

# gpt-oss-120b

## 出来ること

- OpenAIのオープンウェイト大規模言語モデル。公式カードは汎用の推論・エージェント用途、関数呼び出し、構造化出力、ファインチューニングを案内し、推論レベルをlow・medium・highから設定できるとしている。

## 目的・背景

- 公式カードによると、gpt-oss-120bは117Bパラメータ（うち5.1B active）で、単一80GB GPUに収まる用途向けとして公開されている。モデルはHarmony形式を前提としており、公式カードはその形式以外では正しく動作しないと記載。X投稿者は13モデルを約1TB分導入して試し、このモデル以外の12モデルが動いたと報告している。

## 収録ファイル

- Hugging Faceのモデルリポジトリで重みを配布。公式カードにはHugging Face CLIで`openai/gpt-oss-120b`の`original/*`を取得する手順がある。

## 実行条件

- 公式カードは単一80GB GPU（NVIDIA H100またはAMD MI300X等）を想定し、MXFP4量子化について説明している。Transformers例では`transformers`、`kernels`、`torch`を使用。Ollama、vLLM、LM Studioでの利用例も掲載。公式資料は投稿者のRTX 5060 Ti 16GB×2環境での動作を保証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式Transformers例では`pipeline("text-generation", model="openai/gpt-oss-120b", torch_dtype="auto", device_map="auto")`を使い、チャットテンプレートでHarmony形式を適用して生成する。Ollamaでは`ollama pull gpt-oss:120b`後に`ollama run gpt-oss:120b`とする手順も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
