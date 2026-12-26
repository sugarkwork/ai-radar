---
name: "Qwen4-35B-A3B-opencode-adapted"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen4-35B-A3B-opencode-adapted"
model: "harness-hub/Qwen4-35B-A3B-opencode-adapted"
license: "apache-2.0"
downloads: 392
likes: 47
created: "2026-12-21"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "評価結果は配布者が記載した特定条件下の報告であり、独立した再検証ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/alfredplpl/status/2136721742081196303"]
fetched_at: "2026-12-26T14:04:50.102236+00:00"
---

# Qwen4-35B-A3B-opencode-adapted

## 出来ること

- Qwen/Qwen4-35B-A3BをOpenCodeの背後で使うためのLoRAアダプター。low、high、xhighの推論強度に同じアダプターを利用できる。モデルカードにはvLLMでの提供方法、OpenCodeの接続設定、ベースモデルへのマージ手順がある。

## 目的・背景

- 配布者はTRLで3段階の推論強度を同時に使って強化学習し、各強度に合わせた出力長ペナルティを用いたと説明している。配布者の評価報告では、OpenCode 2.2.7などの条件で、解決済み試行あたりの出力トークン数がベースモデルより少ない一方、ベンチマークの平均解決率差は各強度でおおむね3ポイント以内とされる。

## 収録ファイル

- Qwen4-35B-A3B向けLoRAアダプター。Hugging Faceの配布ページ上でApache-2.0と表示。GGUF版は別リポジトリとして案内されている。

## 実行条件

- モデルカードの例では、ベースモデルQwen/Qwen4-35B-A3B、vLLM、Transformers、PEFT、およびOpenCodeを使用する。例示された評価環境はvLLM 0.35.0rc1.dev384、Transformers 5.25.1、OpenCode 2.2.7、256kコンテキスト。vLLMではtokenizer-mode hfを指定し、LoRA rank上限32を設定する。必要な実機メモリ量はモデルカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例に従い、まず `hf download harness-hub/Qwen4-35B-A3B-opencode-adapted --local-dir qwen4-opencode` で取得し、vLLMでベースモデルとLoRAを提供する。次にOpenCodeの設定でOpenAI互換プロバイダーのbaseURLをローカルのvLLMエンドポイントへ向け、モデル名を `local/qwen4-opencode` に指定する。カードにはマージして保存するPython例もある。

## 変更履歴

- 2026-12-26: 初回登録
