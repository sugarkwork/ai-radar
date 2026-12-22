---
name: "US Government Open Data MCP"
genre: "mcp-server"
url: "https://github.com/lzinga/us-gov-open-data-mcp"
flags: ["unverified"]
risk_notes: "READMEは、一部エンドポイントが予想外の結果を返す、パラメーター対応が不完全、または文書と異なる挙動をする可能性があると説明している。個々のAPI・エンドポイントの正確性は未確認。"
repo: "lzinga/us-gov-open-data-mcp"
stars: 115
forks: 30
open_issues: 1
size_kb: 1305
language: "TypeScript"
created: "2026-02-24"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:47:39.574134+00:00"
---

# US Government Open Data MCP

## 出来ること

- 公式READMEによると、米国政府など40以上のAPIを扱うMCPサーバーとTypeScript SDKで、300以上のツールを提供する。経済、医療、立法、金融、環境などのデータが対象。複数機関のデータを組み合わせる案内、WASMサンドボックスでのJavaScript実行、必要なモジュールや分野だけを読み込む設定、stdioとHTTP Streamの通信方式、キャッシュ、レート制限と再試行を備えると説明されている。これらはREADME上の説明であり、個別の機能や結果は独立検証していない。

## 目的・背景

- READMEは、政府APIの複雑または不統一なスキーマに対応し、政府データへのアクセスを容易にするコミュニティ主導のプロジェクトと説明している。API文書の解析、型定義の生成、ツール実装のひな形作成にAIを利用したとも記載している。

## 依存関係

- MCPサーバーの実行にはNode.js 22以降が必要とREADMEに記載。APIによってはキーが必要で、例としてFRED_API_KEYとDATA_GOV_API_KEYを設定する構成が掲載されている。必要なキーは利用するAPIによって異なる。

## 実行条件

- README記載のクイックスタートは `npx us-gov-open-data-mcp`。VS Code / Copilotでは `.vscode/mcp.json`、Claude Desktopでは `claude_desktop_config.json` にサーバー設定を追加する手順がある。SDK単体を使う場合は `npm install us-gov-open-data-mcp`。例示されたFRED SDK呼び出しには、スクリプトを実行するNode.jsプロセスの環境変数 `FRED_API_KEY` が必要と明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以降を用意する。2. 利用するAPIにキーが必要なら取得し、READMEのAPIキー案内に従って設定する。3. MCPサーバーを試す場合は `npx us-gov-open-data-mcp` を実行するか、利用クライアントのMCP設定にREADME掲載のJSON例を追加する。SDKを使う場合は `npm install us-gov-open-data-mcp` の後、必要なAPIキーをNode.jsプロセスの環境に設定してSDK関数を呼び出す。動作・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
