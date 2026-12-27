---
name: "jev-gateway"
genre: "coding-agent"
url: "https://github.com/vinilana/jev-gateway"
repo: "vinilana/jev-gateway"
license: "MIT"
stars: 327
language: "TypeScript"
created: "2026-09-18"
updated: "2026-11-23"
forks: 43
open_issues: 17
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 348
archived: false
flags: ["unverified"]
risk_notes: "READMEには利用するJevプロバイダーの選択肢とAPIキー要件がありますが、料金や各プロバイダーの利用条件はここでは確認できません。README記載の機能・比較方法は作者の説明であり、実用上の効果は独立検証されていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132105960273408305"]
fetched_at: "2026-12-27T02:33:23.735347+00:00"
---

# jev-gateway

## 出来ること

- コーディングエージェントがツールを選ぶ場面でJevに判断を依頼し、それ以外のリクエストは通常のLLMへ送るローカルゲートウェイです。READMEではCodex、Claude Code、OpenCode、Kiloに加え、Gemini CLI、Devin、OpenAI・Anthropic・Google Gemini API互換クライアント向けの起動コマンドを案内しています。Jevが利用できない場合などはリクエストを通常のLLMへ通すと説明されています。

## 目的・背景

- READMEによると、ツール選択を高価な推論モデルに任せず、TypeSafeの高速判断モデルJevへ委ねることを目的としています。作者は、Jevの判断に確信がある場合はツール選択を誘導し、そうでない場合は通常どおり通すと説明しています。効果や速度の独立測定は確認できていません。

## 依存関係

- Node.js 22.15以降、JevのAPIキー、利用するコーディングエージェントのインストールとログインが必要です。Jevへの接続先としてTypeSafe、OpenRouter、Vercel AI Gateway、OpenCodeを選べるとREADMEに記載されています。

## 実行条件

- README記載の最短導入は `npm install -g jev-gateway` の後、`jev-codex` などの起動コマンドを使う方法です。初回起動時にJevの接続先とキーを設定し、キーを実際の呼び出しで確認して `~/.jev-gateway/.env` に保存すると説明されています。ゲートウェイは `127.0.0.1` のみで待ち受け、通常のエージェント起動コマンドはそのまま使えるとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.15以降と対象エージェントを用意します。2. `npm install -g jev-gateway` を実行します。3. `jev-codex`、`jev-claude`、`jev-opencode` などを起動し、初回質問でJevの接続先とAPIキーを設定します。4. `jev-codex --dashboard` などでダッシュボードを開きます。

## 変更履歴

- 2026-12-27: 初回登録
