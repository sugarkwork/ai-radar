---
name: "Tollbooth DPYC"
genre: "mcp-server"
url: "https://github.com/lonniev/tollbooth-dpyc"
repo: "lonniev/tollbooth-dpyc"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-02-18"
updated: "2026-12-21"
forks: 0
open_issues: 2
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
size_kb: 9750
archived: false
flags: ["unverified"]
risk_notes: "課金フロー、暗号化、決済、デプロイを含むREADME記載の機能・手順は独立に検証していない。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/lonniev/status/2134854136445153684"]
fetched_at: "2026-12-21T05:28:29.849136+00:00"
---

# Tollbooth DPYC

## 出来ること

- READMEは、MCPサーバーのツール単位でBitcoin Lightning経由のプリペイドクレジットを課金し、ツール呼び出し時に残高を確認して差し引く仕組みを説明している。これらはREADMEによる機能説明で、独立した動作確認はしていない。

## 目的・背景

- READMEによると、従来の月額APIキー運用やリクエストごとのL402決済に代えて、まとめて購入したクレジットを使う方式を提供する。READMEは「No stops. No negotiations. No per-request friction.」と説明しているが、実際の運用上の効果は未確認。

## 依存関係

- READMEのQuick Startでは `pip install "tollbooth-dpyc[nostr]" fastmcp` を案内している。記載された例はPythonで、FastMCP、MCPのIcon型、Tollboothのidentity/runtime/credential_templatesモジュールを使用する。

## 実行条件

- READMEはPython 3.12以上を示し、デプロイ例として `TOLLBOOTH_NOSTR_OPERATOR_NSEC` 環境変数を設定して `fastmcp run server.py` を実行する手順を載せている。後続のブートストラップや外部サービスを含む運用条件の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、1) `pip install "tollbooth-dpyc[nostr]" fastmcp`、2) FastMCPサーバーと `ToolIdentity` を定義、3) `OperatorRuntime` を作成、4) `register_standard_tools` と `@runtime.paid_tool(...)` でツールを登録、5) `TOLLBOOTH_NOSTR_OPERATOR_NSEC` を設定して `fastmcp run server.py` を実行する。READMEはこれを5分で構築する例として提示しているが、所要時間や実行結果は独立に確認していない。

## 変更履歴

- 2026-12-21: 初回登録
