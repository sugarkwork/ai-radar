---
name: "crawlseo"
genre: "mcp-server"
url: "https://github.com/crawlseo/crawlseo"
flags: ["unverified"]
risk_notes: "機能と構成はREADMEに基づく。具体的なインストールコマンドとバージョン要件は添付範囲では確認できない。"
repo: "crawlseo/crawlseo"
stars: 758
forks: 116
open_issues: 6
size_kb: 6623
language: "TypeScript"
created: "2026-04-06"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 72
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/stretchcloud/status/2136213577170096581"]
fetched_at: "2026-12-25T08:38:13.419010+00:00"
---

# crawlseo

## 出来ること

- Search Consoleのクリック数・表示回数・掲載順位、Google AI検索の指標、サイトクロール結果、Core Web Vitalsを集約する。MCP経由でClaudeやCursorからデータを読み取れる。MCPの操作は読み取り専用と説明されている。

## 目的・背景

- SEOとGoogle AI検索での可視性を自分のサーバーで監視する。構造化データ、Open Graph、llms.txtなどの確認にも対応するとREADMEは説明している。

## 依存関係

- Docker Compose、またはNode.jsとPostgreSQLで運用する構成。Google連携には独自のOAuthクライアントを使用する。Bing Webmaster ToolsとDataForSEOは任意で、それぞれAPIキーが必要。

## 実行条件

- Docker用イメージはlinux/amd64とlinux/arm64を提供すると記載。クロールは既定で最大2,000ページ。Google等への外部通信があり、定期処理は設定で停止できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたDocker Composeまたは手動構成を選ぶ。Google連携を使う場合はOAuthクライアントを用意し、Settings > Connectionsで必要な接続を設定する。MCP利用時は自分のインスタンスでアクセスキーを作成する。

## 変更履歴

- 2026-12-25: 初回登録
