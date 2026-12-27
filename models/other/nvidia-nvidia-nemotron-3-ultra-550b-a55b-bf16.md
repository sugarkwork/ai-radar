---
name: "NVIDIA Nemotron 3 Ultra 550B-A55B BF16"
genre: "other"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16"
model: "nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16"
license: "other"
downloads: 230539
likes: 442
created: "2026-06-03"
updated: "2026-08-24"
flags: ["unverified"]
risk_notes: "公式モデルカードの最低GPU要件は8x GB200/B200/GB300/B300、16x H100、または8x H200です。元投稿のRTX 5060 Ti 16GB×2・RAM 64GBでの実行可否や性能は、公式資料では確認できません。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:10:37Z"
---

# NVIDIA Nemotron 3 Ultra 550B-A55B BF16

## 出来ること

- NVIDIAのモデルカードは、複雑なエージェント処理、長文脈分析、コード・数学・科学に関する推論、会話、ツール利用向けのテキスト生成モデルと説明しています。入力と出力はいずれもテキストです。これらは提供元の説明であり、個別環境での性能を保証しません。

## 目的・背景

- NVIDIAが開発した550Bパラメータ（55B active）のLatentMoEモデルです。Mamba-2、MoE、Attentionを組み合わせ、Multi-Token Prediction（MTP）を採用しています。モデルカードには最大1M tokensのコンテキスト長が記載されています。

## 収録ファイル

- 対象リポジトリはBF16版です。配布APIのメタデータではSafetensorsの総サイズは1,121,060,965,080 bytesです。

## 実行条件

- モデルカード記載の最低GPU要件は8x GB200/B200/GB300/B300、16x H100、または8x H200です。ソフトウェア統合欄にはNeMo 26.04.01、Linux、NVIDIA Ampere A100 / Blackwell / Hopper H100-80GB互換とあります。

対応言語: モデルカードが対応言語として列挙するのは英語、フランス語、スペイン語、イタリア語、ドイツ語、日本語、ヒンディー語、韓国語、ブラジルポルトガル語、中国語。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16）
日本語対応: モデルカード上の対応言語に日本語を含みます。日本語の個別タスク品質や利用条件はここでは検証していません。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16）

## 使い方

- モデルカードにはTransformersのpipelineおよびAutoTokenizer/AutoModelForCausalLM利用例があり、依存関係として `pip install -U transformers accelerate` を示しています。また、vLLMまたはSGLangでサーバーを起動し、OpenAI互換APIから呼ぶ例も記載されています。ここでは実行確認していません。

## 変更履歴

- 2026-12-27: 初回登録
