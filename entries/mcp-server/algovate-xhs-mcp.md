---
name: "xhs-mcp"
genre: "mcp-server"
url: "https://github.com/Algovate/xhs-mcp"
repo: "Algovate/xhs-mcp"
license: "MIT"
stars: 60
language: "TypeScript"
created: "2025-09-25"
updated: "2026-12-10"
forks: 13
open_issues: 5
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 2260
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/lovelyy2j1x/status/2131999025876627883"]
fetched_at: "2026-12-27T03:38:55.295330+00:00"
---

# xhs-mcp

## 出来ること

- 公式READMEでは、小紅書（Xiaohongshu）向けCLIおよびMCPサーバーとして、アカウントログイン、検索・閲覧、コメント、画像・動画投稿、クリエイターセンターでのノート管理に対応すると説明されています。READMEは0.8.16以降について、既存Cookieを読み込み、セッションに応じて更新を保存すると記載しています。これらはプロジェクトの説明に基づく機能情報で、独立した動作検証を示すものではありません。

## 目的・背景

- 小紅書の操作をCLIまたはMCPクライアントから利用するためのプロジェクトです。READMEにはCLIとMCPの利用開始例が掲載されています。

## 依存関係

- 公式READMEにNode.js 20.19以上が必要と記載されています。

## 実行条件

- CLIは`npx xhs-mcp`で起動し、MCPサーバーはクライアントからstdioモードで起動する設定例がREADMEにあります。ログイン例は`npx xhs-mcp login --timeout 120`です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの例: `npx xhs-mcp browser`、`npx xhs-mcp login --timeout 120`、`npx xhs-mcp status`、`npx xhs-mcp search -k "露营"`。MCPではクライアント設定に`command: "npx"`、`args: ["-y", "xhs-mcp", "mcp"]`を追加します。

## 変更履歴

- 2026-12-27: 初回登録
