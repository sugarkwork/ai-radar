---
name: "YC GraphQL MCP"
genre: "mcp-server"
url: "https://github.com/arthurcolle/yc-graphql-mcp"
repo: "arthurcolle/yc-graphql-mcp"
license: "unknown"
stars: 0
language: "TypeScript"
created: "2026-11-10"
updated: "2026-12-01"
forks: 0
open_issues: 3
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 2264
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく。掲載情報から実機での動作は確認していない。YCの非公式クライアントであり、上流APIや認証・編集権限はYCが管理する。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/arthurcolle/status/2119954411799584770"]
fetched_at: "2026-12-04T04:34:09.803709+00:00"
---

# YC GraphQL MCP

## 出来ること

- YC GraphQL APIに接続するローカルMCPサーバー。README記載では、申請内容や創業者プロフィールの読み取り、編集可能項目の確認、変更案の差分プレビュー、変更の送信、保存後の回答の読み戻し検証を提供する。スキーマ調査、操作の登録・実行、ミューテーションのプレビューやレシート確認にも対応する。READMEは22ツールを記載。

## 目的・背景

- MCPクライアントからYC申請内容を読み、回答の変更を確認しながら扱うための非公式クライアント。上流API、認証ルール、申請の編集権限はYCが管理する。

## 依存関係

- README記載の導入手順はNode.js、npm、Playwright Chromiumを使用する。Node.js 22.13以上が必要とされ、Node 24または26が推奨されている。

## 実行条件

- Node.js 22.13以上。ログインにはChromiumブラウザーでの手動サインインが必要。通常のAPI要求はNode.jsから送信し、任意のChrome拡張トランスポートもある。認証ファイルと状態ディレクトリは本人のみがアクセスできる権限にするようREADMEが指示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースを取得し、`npm ci --ignore-scripts`、`npm run build`、`npx playwright install chromium`を実行してから`npm run login`でサインインする。MCPホストに`dist/cli.js`と`--auth-file`、`--state-dir`を指定する設定を追加する。認証ファイルはMCP引数、チャット、ソース管理、ログに含めない。

## 変更履歴

- 2026-12-04: 初回登録
