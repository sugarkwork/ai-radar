---
name: "muse-mcp"
genre: "mcp-server"
url: "https://github.com/gustavomunix/muse-mcp"
repo: "gustavomunix/muse-mcp"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-07"
forks: 0
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 54
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:48:07.471782+00:00"
---

# muse-mcp

## 出来ること

- READMEによると、Muse Code CLI（`muse exec`）へ処理を委譲するstdio MCPサーバーです。`muse_exec`で実行、`muse_status`でMuseのバージョン・ログイン状態・利用可能なモデルIDを確認、`muse_resume`で既存セッションを継続、`muse_export`でセッションをJSONへ出力できます。READMEは、MVPにはストリーミングとホストエージェントのツール連携がないと説明しています。

## 目的・背景

- READMEでは、HTTP APIを直接呼ばずインストール済みの`muse` CLIを利用する設計と説明しています。ログイン、モデル選択、セッション、サンドボックスはCLI側が担い、このブリッジはAPIキーを扱わないと記載されています。

## 依存関係

- Node.js、npm、Muse Code CLIが必要です。`muse`をPATHに通すか、`MUSE_COMMAND`または`MUSE_BIN`に絶対パスを設定します。インストール時にnpmのprepareスクリプトがTypeScriptをビルドします。

## 実行条件

- README記載の接続先はOpenCodeとClaude Codeです。サーバーは`node dist/index.js`で起動します。`dist/`はリポジトリに含まれないため、チェックアウトごとに`npm install`または`npm run build`が必要です。マーケットプレイス経由のClaude Code導入ではビルド済みファイルがなく起動できないため、READMEはビルド済みローカルチェックアウトを案内しています。通常実行ではMuseのサンドボックスを有効にし、`yolo: true`は承認とサンドボックスの検査を迂回するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリで`npm install`を実行します。
2. OpenCodeでは`opencode mcp add muse -- node /abs/path/to/muse-mcp/dist/index.js`を実行します。Claude Codeではビルド済みローカルチェックアウトから`claude --plugin-dir /abs/path/to/muse-mcp`を実行します。
3. `muse_status`で利用可能なモデルIDを確認し、READMEの指示どおり、そのIDを指定して実行します。

## 変更履歴

- 2027-01-01: 初回登録
