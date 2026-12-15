---
name: "Qwen-Fixed-Chat-Templates"
genre: "model-serving"
url: "https://huggingface.co/froggeric/Qwen-Fixed-Chat-Templates"
model: "froggeric/Qwen-Fixed-Chat-Templates"
license: "apache-2.0"
downloads: 0
likes: 1907
created: "2026-04-23"
updated: "2026-09-04"
flags: ["unverified"]
risk_notes: "互換性や不具合修正の効果は配布者の説明に基づき、独立した動作確認ではありません。対象モデルと推論エンジンの組み合わせごとの実用性・再現性は未確認です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120095634166333945"]
fetched_at: "2026-12-15T08:32:49Z"
---

# Qwen-Fixed-Chat-Templates

## 出来ること

- Qwen 3.5、3.6、3.8向けのJinjaチャットテンプレートを提供する。配布者は、複数の推論エンジンで利用でき、テンプレート描画、KVキャッシュ、ツール呼び出しなどに関する問題を修正すると説明している。これらの効果は独立検証されていない。

## 目的・背景

- 配布者は、公式テンプレートに描画エラーやツール呼び出し時の停止などの問題があるとして、修正版テンプレートを公開している。問題の発生条件と修正効果は、モデル・エンジンの組み合わせごとに未確認。

## 収録ファイル

- ルートに共通テンプレートの `chat_template.jinja` と一行形式の `chat_template_oneline.txt` がある。`scripts/check_applied.py` などの診断・テスト用スクリプトも掲載されている。

## 実行条件

- Hugging Face Jinjaテンプレートに対応する推論エンジンが必要。配布ページでは llama.cpp、LM Studio、vLLM、SGLang、MLX/oMLX などを例示している。エンジンごとに設定方法が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページでは、Hugging Face Hub CLIを使う例として `pip install huggingface_hub[hf_xet]` の後に `hf download froggeric/Qwen-Fixed-Chat-Templates --local-dir Qwen-Fixed-Chat-Templates` を実行する手順を示している。llama.cppの例は `llama-server -m your_model.gguf --jinja --chat-template-file chat_template.jinja --reasoning-format deepseek`。LM StudioではQwenモデルのPrompt Template欄にテンプレート内容を設定する案内がある。

## 変更履歴

- 2026-12-15: 初回登録
