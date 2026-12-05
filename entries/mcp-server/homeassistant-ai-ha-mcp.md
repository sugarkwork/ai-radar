---
name: "HA-MCP"
genre: "mcp-server"
url: "https://github.com/homeassistant-ai/ha-mcp"
repo: "homeassistant-ai/ha-mcp"
license: "MIT"
stars: 8114
language: "Python"
created: "2025-09-14"
updated: "2026-11-25"
forks: 479
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 66717
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2119817291697107279"]
fetched_at: "2026-11-25T13:19:25.678077+00:00"
---

# HA-MCP

> 出典の確認日時: 2026-11-25 13:18 UTC ～ 2026-11-25 13:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Home AssistantをAIアシスタントから管理・自動化するMCPサーバー。READMEでは87 toolsと記載され、Claude、ChatGPTなどのAIクライアントとの接続方法が案内されています。ツールの管理、機能フラグ、バックアップ、テーマを扱う管理パネルも説明されています。

## 目的・背景

- Home Assistantの操作をAIクライアントから行うためのサーバーです。READMEでは、Home Assistant内で動く統合機能を推奨方式とし、アプリ、Docker、uvx/PyPI、stdioなどの方式も説明しています。

## 依存関係

- README記載の統合機能はHome Assistant内でサーバーを実行します。別方式の依存関係の詳細はREADMEの提示部分では確認できません。

## 実行条件

- 統合機能はHome Assistant 2026.11.0以上が必要とREADMEに記載されています。現行安定版のみ公式サポート対象で、技術上の下限にあたる旧版の動作は保証されません。Home Assistant管理者用アクセストークン、またはHA-MCP専用管理者アカウントを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Home AssistantのMarketplaceでHA-MCP統合機能をインストールし、Home Assistantを再起動します。統合を追加して接続方法と認証情報を設定し、Configure画面に表示される接続URLをAIクライアントに登録します。READMEでは、実際の利用アカウントではなくHA-MCP専用のローカルアクセス限定管理者アカウントを作る方法も案内しています。

## 変更履歴

- 2026-12-05: 初回登録
