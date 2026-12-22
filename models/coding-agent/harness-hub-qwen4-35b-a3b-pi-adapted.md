---
name: "Qwen4-35B-A3B-pi-adapted"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted"
model: "harness-hub/Qwen4-35B-A3B-pi-adapted"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Terminal-Bench 2.1 の low では正答率が66.9%から62.4%に低下。省トークン効果は両モデルが解けた課題での比較であり、一般的な改善は保証されない。"
downloads: 1450
likes: 33
created: "2026-12-18"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134564592177025410"]
fetched_at: "2026-12-21T06:58:00Z"
---

# Qwen4-35B-A3B-pi-adapted

## 出来ること

- Qwen4-35B-A3B を Pi コーディングエージェントで使うための LoRA アダプター。low・high・xhigh の3段階で同じ重みを使用する。

## 目的・背景

- 配布者は各推論段階を同時に学習し、正解時の出力長とツール呼び出しに応じた報酬を設定した。SWE-bench Pro Hard 51では high の正答率は両モデル69.3%。アダプター high の解答成功時出力トークン数はベース low より21%少なかった。出典は公式モデルカード。

## 収録ファイル

- PEFT 用 LoRA アダプター。ベースモデルは Qwen/Qwen4-35B-A3B。llama.cpp 用のマージ済み GGUF は別リポジトリで配布。

## 実行条件

- 公式手順は vLLM、ベースモデル、LoRA、Pi 1.8.0 と Node.js 22.19 以上を使用。評価時は vLLM 0.35.0rc1.dev384、transformers 5.25.1。tokenizer-mode は hf、Pi の API は openai-completions を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順では `hf download harness-hub/Qwen4-35B-A3B-pi-adapted --local-dir qwen4-pi` で取得。vLLM でベースモデルを起動し、`--enable-lora --max-lora-rank 32 --lora-modules qwen4-pi=./qwen4-pi` を指定する。ツール解析・推論設定と Pi の models.json は公式モデルカードの手順に従う。

## 変更履歴

- 2026-12-22: 初回登録
