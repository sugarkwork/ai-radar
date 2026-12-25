---
name: "Qwen3.8-27B-opencode-adapted"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-opencode-adapted"
model: "harness-hub/Qwen3.8-27B-opencode-adapted"
license: "apache-2.0"
downloads: 1096
likes: 170
created: "2026-11-16"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123598465523384741"]
fetched_at: "2026-12-25T08:48:05Z"
---

# Qwen3.8-27B-opencode-adapted

## 出来ること

- Qwen3.8-27Bに適用するOpenCode向けLoRA。ソフトウェア開発や端末操作のエージェント作業向けに学習されている。配布者はOpenCode上の比較で、thinking無効時のSWE-bench Pro難問51件においてベース35.3%、適用後51.0%と報告している。評価はテキストのみ、各課題1試行、最大100ステップ。結果は配布者によるもので、他の構成での性能は未確認。

## 目的・背景

- OpenCodeのツール操作を含む課題でAsyncGRPOとLoRAを使用した。配布チェックポイントは150ステップ時点。配布者はthinkingを無効にした構成を推奨している。

## 収録ファイル

- adapter_model.safetensors、adapter_config.json、tokenizer.json、tokenizer_config.json、chat_template.jinja、README.mdなど。ベースモデルの重みは別途必要。

## 実行条件

- ベースはQwen/Qwen3.8-27B。モデルカードはvLLMのLoRA対応構成、PEFTによるマージ、transformers serveを使う手順を掲載している。OpenCodeの学習・評価には@opencode/cli 2.2.7を使用。学習用B200は推論時の必須要件としては記載されていない。OS別の要件と最低VRAMは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードではvLLMでLoRAを有効にし、アダプターをqwen3.8-opencodeという名前で登録する。thinkingを無効にし、OpenCodeの設定ファイルにOpenAI互換プロバイダーとhttp://localhost:8000/v1を指定する。実行例は opencode run --standalone --model local/qwen3.8-opencode。設定全文は配布元READMEを参照。

## 変更履歴

- 2026-12-25: 初回登録
