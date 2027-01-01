---
name: "Bright Data MCP"
genre: "mcp-server"
url: "https://github.com/brightdata/brightdata-mcp"
repo: "brightdata/brightdata-mcp"
license: "MIT"
stars: 2826
language: "JavaScript"
created: "2025-04-15"
updated: "2026-12-31"
forks: 344
open_issues: 4
commits_30d: 59
commit_cadence: "daily"
commits_90d: 100
size_kb: 67206
archived: false
flags: ["unverified"]
risk_notes: "添付READMEではホスト型サーバーの接続URLが省略されているため、そのURLは確認できていない。料金・無料枠の条件はREADME記載に基づき、別途照合していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/DivyanshT91162/status/2138265793129537845"]
fetched_at: "2027-01-01T22:10:47.171632+00:00"
---

# Bright Data MCP

## 出来ること

- READMEでは33個のツールを提供すると説明。Bing・Googleの検索結果取得、URLのMarkdown・テキスト・HTML・JSON-LD化、各種サイト向けスクレーパーによる構造化データ取得、企業・人物検索、データセット検索、リモートブラウザー操作、ChatGPTの応答取得を挙げている。

## 目的・背景

- AIエージェントやLLMがMCP経由で公開ウェブデータへアクセスするためのサーバー。ホスト型サーバーと、`npx @brightdata/mcp`で起動するローカル構成の2方式をREADMEに記載。

## 依存関係

- ローカル構成の例はNode.jsパッケージ`@brightdata/mcp`を`npx`で起動し、`API_TOKEN`を設定する。ホスト型の利用にもBright Dataアカウント設定から取得するAPIトークンが必要と記載。

## 実行条件

- README記載の無料枠は月5,000リクエストで毎月更新、クレジットカード不要。無料枠超過後は、資金を入金している場合に従量課金が発生し得ると説明。Search & Scrapeは1,000件あたり$1.50、Browser Navigationは1GBあたり$8。ローカル実行には`npx`対応環境が必要だが、README本文にNode.jsの具体的なバージョン指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル利用は、MCPクライアント設定にサーバー名を登録し、`command`を`npx`、`args`を`["@brightdata/mcp"]`、環境変数`API_TOKEN`を自分のトークンに設定する。ホスト型はMCPクライアントへサーバーURLを追加する手順だが、添付READMEではURLが省略されている。

## 変更履歴

- 2027-01-01: 初回登録
