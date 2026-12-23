---
name: "Qwen3.8-27B-pi-adapted"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted"
model: "harness-hub/Qwen3.8-27B-pi-adapted"
license: "apache-2.0"
downloads: 3033
likes: 877
created: "2026-11-16"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "元投稿のSWE-bench Pro（Hard 51）29.4%→62.7%は、モデルカードが後に訂正した旧値。配布元の訂正値は39.2%→64.7%。Terminal-Bench 2.1は39.5%→55.8%。いずれもpi上での配布元評価であり、独立実測ではない。llama.cpp向けGGUF版はモデルカードで再評価されていない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2122802339283345627"]
fetched_at: "2026-12-23T06:24:15.503683+00:00"
---

# Qwen3.8-27B-pi-adapted

## 出来ること

- 配布元は、このQwen/Qwen3.8-27B向けLoRAをpiコーディングエージェントのソフトウェア開発・ターミナル作業用に強化したものと説明している。公式モデルカード掲載のpi評価では、thinking off・同一条件で、SWE-bench Pro（Hard 51）が39.2%から64.7%、Terminal-Bench 2.1が39.5%から55.8%になった。評価は各タスク1回、最大100ステップで、本文に記載された配布元の結果。

## 目的・背景

- 汎用モデルを特定のエージェント用ハーネスに合わせるため、強化学習でLoRAを学習したモデル。配布元は、piでの評価と学習設定をモデルカードに公開している。

## 収録ファイル

- Qwen/Qwen3.8-27BをベースとするLoRAアダプター。公式モデルカードにPEFTでの読み込み、マージ手順がある。

## 実行条件

- 公式モデルカードのvLLM例では、LoRA対応、Qwen用tool-call parserとreasoning parser、thinking off、最大コンテキスト長131072などを指定する。piはNode.js 22.19以降が必要と記載。ベースモデルはQwen/Qwen3.8-27B。必要な実機メモリや環境別の性能はここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の手順では、vLLMで `Qwen/Qwen3.8-27B` を `--enable-lora` と `--lora-modules qwen3.8-pi=harness-hub/Qwen3.8-27B-pi-adapted` を付けて配信する。piの `~/.pi/agent/models.json` にローカルサーバーを登録し、`api` を `openai-completions`、モデルIDを `qwen3.8-pi` として設定後、`pi --provider local --model qwen3.8-pi` で利用する。詳細な起動オプションは公式モデルカード参照。

## 変更履歴

- 2026-12-23: 初回登録
