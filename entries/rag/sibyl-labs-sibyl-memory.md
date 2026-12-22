---
name: "Sibyl-Memory"
genre: "rag"
url: "https://github.com/Sibyl-Labs/Sibyl-Memory"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の95.6%を配布プラグインの評価値として扱うとREADMEと食い違う。95.6%はアーキテクチャ、配布プラグインは95.1%と記載されている。 元投稿の95.6%はアーキテクチャの評価値。READMEでは配布プラグインは95.1%（選好質問を除く447/470、全500問では90.6%）と区別されている。評価結果は独立実測していない。記憶ツールにはアカウントと有効な署名付き利用権が必要で、完全なオフライン運用には制約がある。"
repo: "Sibyl-Labs/Sibyl-Memory"
stars: 201
forks: 21
open_issues: 7
size_kb: 5517
language: "Python"
created: "2026-05-20"
updated: "2026-11-30"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 17
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122540257069432836"]
fetched_at: "2026-12-22T13:54:58.703326+00:00"
---

# Sibyl-Memory

## 出来ること

- SQLiteに記憶を保存し、5階層の構造とFTS5全文検索を利用する。ベクトルDBや埋め込みモデルは不要。Hermes Agent、MCP対応クライアント、LangGraph向けの連携パッケージを提供する。

## 目的・背景

- エージェントの長期記憶をローカルの単一ファイルで管理するためのSDK。READMEによると記憶内容は外部送信されない。アカウント認証、利用権更新、容量確認、設定に応じた操作数の送信には外部APIを利用する。

## 依存関係

- Python 3.10以上。基盤はSQLiteとFTS5。Hermes連携にはsibyl-memory-hermes、MCP連携にはsibyl-memory-mcp、LangGraph連携にはsibyl-memory-langgraphを使用する。

## 実行条件

- Linux、macOS（Apple Silicon・Intel）、WindowsのWSL2に対応。ネイティブWindowsは非対応。記憶ツールの使用にはアカウント有効化が必要。READMEによると利用権は最大14日間オフラインで使用でき、既存のローカル記憶の読み取りはアカウントなしでも可能。Freeが既定で、Proは自己学習・記憶リンターの利用とローカル上限の解除を提供する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hermes連携の手順は `pip install sibyl-memory-cli`、`sibyl init`、`sibyl setup hermes`。初期化時にブラウザーでアカウントを有効化する。

## 変更履歴

- 2026-12-22: 初回登録
