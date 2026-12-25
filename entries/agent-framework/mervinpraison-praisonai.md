---
name: "PraisonAI"
genre: "agent-framework"
url: "https://github.com/MervinPraison/PraisonAI"
flags: ["unverified"]
risk_notes: "完全オフライン実行には事前のパッケージ・モデル取得とOllamaの起動が必要とREADMEに記載。ブラウザー自動化の具体的な依存関係・実行条件は添付READMEでは不明。"
repo: "MervinPraison/PraisonAI"
stars: 10622
forks: 1760
open_issues: 205
size_kb: 155286
language: "Python"
created: "2024-03-19"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2133511774179618875"]
fetched_at: "2026-12-25T05:01:13.862326+00:00"
---

# PraisonAI

## 出来ること

- READMEでは、Pythonエージェントのチーム構成、引き継ぎ・並列・ループ、メモリとRAG、ツールとMCP、CLIのコーディングエージェント、ブラウザー自動化を紹介している。Telegram、Discord、Slack、WhatsAppへの接続も案内している。

## 目的・背景

- Pythonでエージェントを作成し、チームやチャット連携へ拡張するためのフレームワーク。クラウドモデルとOllamaなどのローカルモデルを選択できるとREADMEは説明している。

## 依存関係

- 基本パッケージはpraisonai。軽量版はpraisonaiagentsで、ローカルモデル利用時にはpraisonaiagents[llm]を案内している。Ollama利用にはOllamaと取得済みモデルが必要。DiscordとSlack用にはBotの追加依存を案内している。

## 実行条件

- クラウド利用の例ではプロバイダーのAPIキーを設定する。Ollama利用では事前にモデルを取得してサービスを起動する。READMEの手順はBash形式で、対応OSやPythonの最低バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ollamaを起動し、`pip install praisonai` と `ollama pull llama3.2` を実行する。必要に応じて `DO_NOT_TRACK=true` を設定する。Pythonで `from praisonai import Agent` を読み込み、`Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")` を作成して `agent.start("Why is the sky blue?")` を呼び出す。

## 変更履歴

- 2026-12-25: 初回登録
