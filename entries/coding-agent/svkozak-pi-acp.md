---
name: "pi-acp"
genre: "coding-agent"
url: "https://github.com/svkozak/pi-acp"
repo: "svkozak/pi-acp"
license: "MIT"
stars: 837
language: "TypeScript"
created: "2025-12-19"
updated: "2026-12-17"
forks: 246
open_issues: 54
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 403
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとMVP段階で未実装または非対応のACP機能があり、Zed以外のクライアントでは互換性に差がある。独立した動作確認は未実施。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136356293103251546"]
fetched_at: "2026-12-25T18:44:49.174843+00:00"
---

# pi-acp

## 出来ること

- pi Coding AgentとACPクライアントの間でACP JSON-RPC 2.0をstdio経由で中継する。READMEには、応答のストリーミング、ツール実行表示、複数セッション、セッション履歴、スラッシュコマンド、コンテキスト使用量とセッションコストの通知などが記載されている。機能の一部はpiのバージョンやクライアントの対応状況に依存する。

## 目的・背景

- piをACP対応エディターや開発クライアントから利用するためのプロトコルアダプター。READMEではZed対応を中心に開発しているとしている。

## 依存関係

- Node.js 22以上と、PATH上で実行できるpi v0.99.0以上が必要。pi本体のモデルプロバイダーやAPIキーは別途設定する。

## 実行条件

- ACPクライアントから起動して利用する。READMEにはZedのACP Registry、npx、npmグローバルインストール、ソースからのビルドによる導入方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ZedなどACP Registry対応クライアントでは、Zedの「zed: acp registry」コマンドから「pi ACP adapter」を選択する。npxで使う場合は、クライアント設定にcommandを「npx」、argsを["-y", "pi-acp"]としたカスタムagent serverを追加する。いずれもpi本体を先にインストールし、モデルプロバイダーを別途設定する。

## 変更履歴

- 2026-12-25: 初回登録
