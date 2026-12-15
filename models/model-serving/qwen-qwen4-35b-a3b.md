---
name: "Qwen4-35B-A3B"
genre: "model-serving"
url: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
model: "Qwen/Qwen4-35B-A3B"
license: "apache-2.0"
downloads: 313071
likes: 9682
created: "2026-12-03"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "投稿にある4GB・6GB・8GB VRAMでの動作は公式モデルカードで確認できず、必要VRAMは量子化形式、コンテキスト長、推論エンジン等に依存するため不明。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/analogalok/status/2128683859537748230"]
fetched_at: "2026-12-15T06:47:57.503930+00:00"
---

# Qwen4-35B-A3B

## 出来ること

- Qwen公式モデルカードによると、画像エンコーダーを備えた因果言語モデルで、総35BパラメータのMoE（3B活性化）に加え、20Bのn-gram埋め込みと2BのMTPを含む。ネイティブコンテキスト長は1,048,576トークン。Transformers、vLLM、SGLang、TokenSpeed等での利用方法が案内されている。性能評価の数値はモデルカード記載のベンチマーク条件・引用元を参照。

## 目的・背景

- Qwen公式モデルカードは、Transformers形式のモデル重みと設定ファイルを公開していると説明している。Apache-2.0ライセンス。投稿者は低VRAM環境での動作や他モデルとのベンチマーク比較を主張しているが、4GB・6GB・8GBでの動作は公式カードから確認できない。

## 収録ファイル

- 公式リポジトリにはTransformers形式のモデル重みと設定ファイルが含まれる。

## 実行条件

- 公式モデルカードはTransformers、vLLM、SGLang、TokenSpeed等との互換性を記載。必要なGPUメモリ量や、投稿にある4GB・6GB・8GB環境での実行条件は確認できない。推論効率やスループットはフレームワークにより異なると公式カードに記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのTransformers例：`pip install -U transformers accelerate` の後、`from transformers import AutoProcessor, AutoModelForMultimodalLM`、`processor = AutoProcessor.from_pretrained("Qwen/Qwen4-35B-A3B")`、`model = AutoModelForMultimodalLM.from_pretrained("Qwen/Qwen4-35B-A3B", device_map="auto")` で読み込む。vLLMの場合は `pip install vllm` の後、`vllm serve "Qwen/Qwen4-35B-A3B"` でサーバーを起動する。実機での動作確認は行っていない。

## 変更履歴

- 2026-12-15: 初回登録
