---
name: "amazon-mcp"
genre: "mcp-server"
url: "https://github.com/JanNafta/amazon-mcp"
flags: ["unverified"]
risk_notes: "価格履歴の外部取得はCamelCamelCamelに接続できる場合に限られ、基本はローカルで蓄積した価格に基づく。アフィリエイト収益や購入判断の有効性は独立確認していない。"
repo: "JanNafta/amazon-mcp"
stars: 5
forks: 2
open_issues: 2
size_kb: 5458
language: "TypeScript"
created: "2026-05-25"
updated: "2026-07-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:29:59.928687+00:00"
---

# amazon-mcp

## 出来ること

- Amazonの商品検索、ASINによる詳細取得、価格履歴の集計、割引商品の検索、目標価格の監視、複数マーケットプレイスの比較をMCPツールとして提供する。価格監視はSQLiteに保存し、オンデマンドで再確認する。日本を含む12のマーケットプレイスを扱うとREADMEに記載されている。

## 目的・背景

- Claude DesktopやClaude CodeなどのMCPクライアントから商品情報を調べるためのサーバー。価格履歴は検索・取得時の価格をローカルに蓄積し、最低・最高・平均価格や買い時の判定を表示する。Amazon Associatesのタグを設定すると購入リンクに付与される。未設定時はタグなしのリンクを返す。

## 依存関係

- READMEの要件はNode.js 18以上。インストールとビルドにnpmを使用する。ローカルの価格履歴・監視にはSQLiteを使用し、CamelCamelCamelからの情報取得は接続可能な場合に試行する。

## 実行条件

- ビルド後のdist/index.jsをNode.jsで起動し、MCPクライアントに登録する。既定のマーケットプレイスはUSで、AMAZON_DEFAULT_MARKETPLACEで変更できる。日本向けの指定はJP。アフィリエイトタグは任意で、日本向けにはAMAZON_ASSOCIATE_TAG_JPを使用する。収益化には対象マーケットプレイスのAmazon Associatesへの登録と適切なタグの設定が必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone https://github.com/JanNafta/amazon-mcp.git を実行する。
2. amazon-mcpディレクトリで npm install、npm run build を順に実行する。
3. Claude Desktopのclaude_desktop_config.jsonのmcpServersに、commandをnode、argsをdist/index.jsの絶対パスとするサーバーを追加する。
4. 必要ならenvにAMAZON_DEFAULT_MARKETPLACE=JPを設定する。
5. Claude Desktopを再起動し、search_productsにqueryと必要に応じてmarketplaceを指定する。Claude CodeではREADME記載の claude mcp add amazon -- node /absolute/path/to/amazon-mcp/dist/index.js で登録できる。

## 変更履歴

- 2026-12-25: 初回登録
