---
name: "StackTheDeal Deals — MCP Server"
genre: "mcp-server"
url: "https://github.com/stackthedeal/stackthedeal-mcp"
flags: ["unverified"]
risk_notes: "価格・在庫の再確認や失効検知の精度は独立検証していない。購入時の最終情報は小売店のページを確認する必要がある。"
repo: "stackthedeal/stackthedeal-mcp"
stars: 0
forks: 0
open_issues: 1
size_kb: 225
language: "unknown"
created: "2026-10-20"
updated: "2026-10-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:29:59.932702+00:00"
---

# StackTheDeal Deals — MCP Server

## 出来ること

- READMEによると、list_dealsでカテゴリ・店舗・割引率などから特売を閲覧できる。search_dealsはキーワード検索、get_dealは個別案件の詳細と有効・期限切れの状態、get_site_statsは掲載件数・店舗・更新情報を取得する。MCP Apps対応クライアントではカード表示、非対応クライアントでは構造化テキストが返る。

## 目的・背景

- AIアシスタントから特売情報を検索するためのホスト型MCPサービス。作者は小売店のページで価格を確認し、終了した案件を失効扱いにすると説明している。掲載価格や在庫は変動し、小売店のページが最終情報となる。

## 依存関係

- リモートのStreamable HTTPに対応するMCPクライアントが必要。READMEはChatGPT、Claude、その他の対応クライアントを例示している。ローカルの依存パッケージやOS要件は記載されていない。

## 実行条件

- 接続先は https://stackthedeal.com/mcp 。READMEによると接続は無料で、認証・APIキー・サインインは不要。ツールは読み取り専用。データ表示時はStackTheDealへの帰属表示と案件ページへのリンクが必要で、全フィードのスクレイピングや一括再配布には書面による許可が必要。リポジトリ内の文書とサーバー記述子はMITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ChatGPTの設定からConnectors → New connectorを開き、名前をStackTheDeal Deals、URLを https://stackthedeal.com/mcp 、認証をNoneに設定する。ClaudeではSettings → Connectors → Add custom connectorから同じURLを登録する。接続後、予算を指定して商品を検索する。

## 変更履歴

- 2026-12-25: 初回登録
