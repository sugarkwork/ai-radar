---
name: "Huihui Qwen3 Coder 30B A3B Instruct Abliterated"
genre: "coding-agent"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated"
model: "huihui-ai/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated"
license: "apache-2.0"
downloads: 5197
likes: 114
created: "2025-08-02"
updated: "2025-08-02"
flags: ["unverified"]
risk_notes: "投稿にある24GB GPU・32GBメモリのMacでのQ4動作、速度・品質、クラウドAPIログがないという主張は、モデルカードでは確認できません。モデルカードは安全フィルタが大幅に低減したと説明し、出力の監視と確認を推奨しています。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mingzi206/status/2123344435975250292"]
fetched_at: "2026-12-24T23:46:24Z"
---

# Huihui Qwen3 Coder 30B A3B Instruct Abliterated

## 出来ること

- コード生成向けのQwen3-Coder派生モデルです。作者はabliterationを適用し、拒否応答を減らしたモデルと説明しています。モデルカードにTransformersでのロード例とOllamaでの実行例が掲載されています。

## 目的・背景

- 作者は、TransformerLensを使わずにLLMの拒否応答を除去する粗い概念実証として作成したと説明しています。安全フィルタが大幅に低減しているため、生成内容の確認を推奨するとモデルカードに記載されています。

## 収録ファイル

- Hugging Face上のモデル重みとトークナイザー。モデルカード表示ではSafetensors、BF16、31Bパラメータです。

## 実行条件

- モデルカードにはTransformersとPyTorchを使うロード例と4-bit量子化設定があります。最低メモリ要件、特定GPUやMacでの動作可否、実測速度は示されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、TransformersのAutoModelForCausalLMとAutoTokenizerからモデルをロードします。Ollamaの実行例は `ollama run huihui_ai/qwen3-coder-abliterated` です。llama.cppやLM Studio向けには量子化版一覧へのリンクがあります。

## 変更履歴

- 2026-12-24: 初回登録
