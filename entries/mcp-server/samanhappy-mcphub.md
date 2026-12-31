---
name: "MCPHub"
genre: "mcp-server"
url: "https://github.com/samanhappy/mcphub"
repo: "samanhappy/mcphub"
license: "Apache-2.0"
stars: 2983
language: "TypeScript"
created: "2025-03-31"
updated: "2026-12-31"
forks: 520
open_issues: 55
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26253
archived: false
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/Karloeb0/status/2138283969707680124"]
fetched_at: "2026-12-31T18:04:09.497824+00:00"
---

# MCPHub

## 出来ること

- 公式READMEによると、MCPHubはAIクライアントとMCPサーバーの間に置くセルフホスト型ゲートウェイ兼コントロールプレーン。複数のローカル・リモートMCPサーバーを接続し、安定したエンドポイントで公開できる。認証・アクセス制御、サーバーやグループの管理、ログ、稼働状態の監視、ブラウザ上の管理画面を備えると説明されている。

## 目的・背景

- 複数のMCPサーバーと対応クライアントを一元的に接続・運用するためのオープンソースのセルフホスト製品。READMEはClaude Code、Cursor、Cherry Studio、OpenWebUIなどのMCP対応アプリとの利用を挙げている。

## 依存関係

- READMEの推奨Docker起動方法ではDockerが必要。ソースから実行またはローカル開発する場合はNode.js 22.0.0以上とpnpm 10.34.9が必要。

## 実行条件

- README記載のDocker起動例は `docker run -p 3000:3000 -v ./data:/app/data samanhappy/mcphub`。初回起動時にADMIN_PASSWORD環境変数が設定されていない場合、ランダムなパスワードが生成されサーバーログに出力される。設定などを保持するには `./data` をマウントする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Dockerを用意する。2. `docker run -p 3000:3000 -v ./data:/app/data samanhappy/mcphub` を実行する。3. 初回起動時にADMIN_PASSWORDを設定していなければ、サーバーログで生成されたパスワードを確認し、ユーザー名 `admin` でログインする。4. MCPサーバーは管理画面から追加するか、初回起動前に `data/mcp_settings.json` を作成して登録する。READMEには `npx` で `time-mcp` を実行する設定例がある。

## 変更履歴

- 2026-12-31: 初回登録
