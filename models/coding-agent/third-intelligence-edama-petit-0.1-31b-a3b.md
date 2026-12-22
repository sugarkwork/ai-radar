---
name: "edama-petit-0.1-31b-a3b"
genre: "coding-agent"
url: "https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b"
model: "third-intelligence/edama-petit-0.1-31b-a3b"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Research Previewで、本番利用向けには検証されていない。長い推論の不安定さ、ツール呼び出しの失敗や意図しない呼び出し、実環境での推論速度・挙動が未確認であることを配布者が記載。日本語・英語以外は最適化されていない。カードのベンチマークは配布者自身のハーネスによる報告であり、独立実測ではない。"
downloads: 901
likes: 75
created: "2026-12-14"
updated: "2026-12-21"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/studio_yebisu/status/2134949588893315497"]
fetched_at: "2026-12-22T07:55:03Z"
---

# edama-petit-0.1-31b-a3b

## 出来ること

- 日本語・英語を主対象とするテキスト生成・推論モデル。モデルカードにはTransformersでのロード例、vLLMとSGLangでのサーバー起動例、OpenAI互換形式のツール呼び出し例が掲載されている。配布者は研究・評価・ファインチューニング実験向けと説明している。画像・動画入力には対応しない。

## 目的・背景

- Third Intelligenceがスクラッチから学習したResearch Preview。配布者の説明では、Hybrid Mamba-2／attention／Mixture-of-Experts構成で、総パラメータ数31.2B、トークンごとの有効パラメータは約3.2B。研究・評価用として公開されており、本番利用向けの検証はされていない。

## 収録ファイル

- Hugging FaceモデルリポジトリにSafetensors形式の重みが掲載されている。モデルカードの表示は31B params、BF16とF32。BF16重みの容量は約62 GBと記載されている。

## 実行条件

- モデルカードの推奨コンテキスト長は64Kトークン。BF16重みは約62 GBで、配布者は単一の80 GB GPUに載る一方、KV cacheとactivation用に残る容量は約10 GBと説明している。Transformers例はtransformersとaccelerate、サービング例はvLLMまたはSGLangを使う。各ランタイムの互換バージョンや他の環境での速度・実挙動はカードに確定情報がない。

対応言語: 主に日本語と英語。これ以外の言語は最適化されていないと配布者が説明。（出典: https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b）
日本語対応: 日本語を主対象の対応言語として明記。（出典: https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b）

## 使い方

- モデルカード記載のTransformers例では、`pipeline("text-generation", model="third-intelligence/edama-petit-0.1-31b-a3b")`を使うか、`AutoTokenizer.from_pretrained`と`AutoModelForCausalLM.from_pretrained(..., device_map="auto")`でロードする。vLLM例では`vllm serve third-intelligence/edama-petit-0.1-31b-a3b --max-model-len 65536 --reasoning-parser nemotron_v3 --enable-auto-tool-choice --tool-call-parser qwen3_coder`を指定する。推奨設定はtemperature 1.0、top_p 0.95、top_k 20。実機での動作確認は未実施。

## 変更履歴

- 2026-12-22: 初回登録
