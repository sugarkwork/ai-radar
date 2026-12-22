---
name: "LangSmith Pi Extension"
genre: "coding-agent"
url: "https://github.com/langchain-ai/langsmith-pi-extension"
repo: "langchain-ai/langsmith-pi-extension"
stars: 7
forks: 5
open_issues: 5
size_kb: 802
language: "TypeScript"
created: "2026-06-01"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 18
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134544417801273831"]
fetched_at: "2026-12-21T07:41:33.175729+00:00"
---

# LangSmith Pi Extension

## 出来ること

- READMEによると、Pi Coding Agentの実行をLangSmithに送信し、ターンの観察、ツール呼び出しのデバッグ、トークン使用量の追跡、個々のLLM呼び出しの確認ができる。実用・再現性は未確認。

## 目的・背景

- Piの実行状況をLangSmithで調査するための拡張。追跡は既定で無効。送信先プロジェクトの既定値は `pi-coding-agent`。

## 依存関係

- Pi、LangSmithアカウントとAPIキーを使用する。READMEのプログラム経由の例では `langsmith`、`@langchain/langsmith-pi-extension`、`@earendil-works/pi-coding-agent` を使用。

## 実行条件

- 環境変数またはJSON設定で追跡を有効化する。設定の優先順位は既定値、`~/.pi/langsmith.json`、作業ディレクトリの `.pi/langsmith.json`、環境変数の順。対応OSや必要バージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@langchain/langsmith-pi-extension` を実行する。
2. `TRACE_TO_LANGSMITH=true` と `LANGSMITH_PI_API_KEY` を環境変数に設定する。
3. Piを起動し、`/langsmith-tracing` で追跡状態を確認する。

## 変更履歴

- 2026-12-22: 初回登録
