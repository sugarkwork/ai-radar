---
name: "solana-py"
genre: "other"
url: "https://github.com/michaelhly/solana-py"
repo: "michaelhly/solana-py"
license: "MIT"
stars: 1448
language: "Python"
created: "2020-08-20"
updated: "2026-12-19"
forks: 350
open_issues: 5
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 41
size_kb: 4272
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/danikkk_wqs/status/2135169717669101690"]
fetched_at: "2026-12-23T03:59:47.432758+00:00"
---

# solana-py

## 出来ること

- Solana JSON RPC APIとのやり取り、トランザクションの構築、SPL Token Programの利用を行うPythonライブラリ。READMEには非同期RPCクライアントとWebSocketクライアントの例もある。

## 目的・背景

- Solanaとやり取りするための基礎Pythonライブラリとして説明されている。

## 依存関係

- READMEのQuickstartでは、先に`solders`をインストールし、その後`solana`をインストールする手順を示している。

## 実行条件

- Python向け。READMEの例はSolana DevnetのRPCおよびWebSocketエンドポイントを使用している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`pip install solders`、続いて`pip install solana`を実行する。非同期RPCの例では`solana.rpc.async_api.AsyncClient`を読み込み、`AsyncClient("https://api.devnet.solana.com")`で接続確認する。

## 変更履歴

- 2026-12-23: 初回登録
