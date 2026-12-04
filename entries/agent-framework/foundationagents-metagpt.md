---
name: "MetaGPT"
genre: "agent-framework"
url: "https://github.com/FoundationAgents/MetaGPT"
repo: "FoundationAgents/MetaGPT"
license: "MIT"
stars: 71509
language: "Python"
created: "2023-06-30"
updated: "2026-01-21"
forks: 9130
open_issues: 169
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 184037
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/abir35627/status/2126641124035244235"]
fetched_at: "2026-11-28T17:35:07.050917+00:00"
---

# MetaGPT

## 出来ること

- 1行の要件から、ユーザーストーリー、競合分析、要件、データ構造、API、文書などを生成する。プロダクトマネージャー、アーキテクト、プロジェクトマネージャー、エンジニアなどの役割を持つLLMを連携させるとREADMEに記載されている。出典: https://github.com/FoundationAgents/MetaGPT

## 目的・背景

- LLMで構成するチームにソフトウェア開発の標準手順（SOP）を適用し、複雑なタスクに協調して取り組ませることを目的としている。出典: https://github.com/FoundationAgents/MetaGPT

## 依存関係

- READMEの導入手順ではPython 3.9以上3.12未満、Node.js、pnpmを案内している。LLM設定例にはOpenAI、Azure、Ollama、GroqなどのAPI種別が記載されている。出典: https://github.com/FoundationAgents/MetaGPT

## 実行条件

- 設定ファイル `~/.metagpt/config2.yaml` を初期化または作成し、LLMのAPI種別、モデル、ベースURL、APIキーなどを設定する。出典: https://github.com/FoundationAgents/MetaGPT

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.9以上3.12未満を用意し、`pip install --upgrade metagpt` でインストールする。Node.jsとpnpmも事前に導入する。`metagpt --init-config` で設定ファイルを作成してLLM接続情報を設定後、`metagpt "Create a 2048 game"` の形式で実行する。これらはREADME記載の手順であり、この審査では実行していない。出典: https://github.com/FoundationAgents/MetaGPT

## 変更履歴

- 2026-12-04: 初回登録
