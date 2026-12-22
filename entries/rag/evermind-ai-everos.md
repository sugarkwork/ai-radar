---
name: "EverOS"
genre: "rag"
url: "https://github.com/EverMind-AI/EverOS"
flags: ["unverified"]
risk_notes: "元投稿が述べるNeMo Relay連携は、提供されたREADME範囲では確認できない。"
repo: "EverMind-AI/EverOS"
stars: 14131
forks: 1008
open_issues: 116
size_kb: 16304
language: "Python"
created: "2025-10-28"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ElliotChen/status/2135304409794167283"]
fetched_at: "2026-12-22T12:48:09.309065+00:00"
---

# EverOS

## 出来ること

- 公式READMEによると、エージェント間で記憶を共有し、Markdownで閲覧・編集できる。テキスト、画像、PDF、音声、Officeファイルの取り込みも説明されている。

## 目的・背景

- エージェントやセッションをまたいで会話の記憶、ユーザープロファイル、スキルを再利用するための仕組み。

## 依存関係

- セルフホストではPython 3.12以上とLLM APIキーを使用。READMEではOpenRouterを既定とし、OpenAI互換プロバイダーまたはOllamaにも対応すると説明。記憶はMarkdown、SQLite、LanceDBで管理する。

## 実行条件

- ローカルの記憶は ~/.everos/ に保存される。Cloud MCPを利用する場合はOAuth対応MCPクライアントを接続する方式も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセルフホスト手順。
1. `pip install everos`
2. `everos init`
3. `~/.everos/everos.toml` の `[llm]` にAPIキーを設定する。
4. `everos server start`

## 変更履歴

- 2026-12-22: 初回登録
