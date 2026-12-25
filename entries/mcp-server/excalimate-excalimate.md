---
name: "Excalimate"
genre: "mcp-server"
url: "https://github.com/excalimate/excalimate"
repo: "excalimate/excalimate"
license: "MIT"
stars: 139
language: "TypeScript"
created: "2026-03-13"
updated: "2026-12-23"
forks: 22
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 50638
archived: false
flags: ["unverified"]
risk_notes: "READMEはコードベースの相当部分がAIで作られ、バグ修正と整理を継続中としている。機能の記述は作者による説明で、独立した動作検証は未実施。リポジトリの更新頻度は取得済み指標でstale。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136363273197076855"]
fetched_at: "2026-12-25T21:15:46.254308+00:00"
---

# Excalimate

## 出来ること

- READMEによると、Excalidrawの図に透明度、位置、拡大縮小、回転、矢印の描画進行などのキーフレームアニメーションを設定でき、MP4、WebM、GIF、アニメーションSVG、Lottie、dotLottieに出力できる。MCPサーバーはAIエージェントから図を作成・アニメーション化でき、HTTPモードではアプリ上の変更をリアルタイムに確認できると説明されている。

## 目的・背景

- 手描きのExcalidraw図をキーフレームアニメーションにするプロジェクト。READMEは、アプリでの図の編集・アニメーション作成に加え、MCPサーバー経由でAIエージェントが図を作成・編集する用途を案内している。

## 依存関係

- MCPサーバーの利用例は `npx @excalimate/mcp-server`。ローカル開発にはNode.js 24と `npm install` を案内している。

## 実行条件

- ブラウザーで動作する静的SPAとして説明されている。MCP連携は任意。HTTPモードはライブプレビューに対応し、Claude Desktopのstdioモードではライブプレビューを使わず、チェックポイント保存後にアプリへ読み込む手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MCPサーバーは `npx @excalimate/mcp-server` で起動する。AIクライアントをサーバーに接続し、READMEの案内に従ってアプリでプレビュー連携する。ローカル開発ではNode.js 24を用意し、`npm install`、`npm run dev` の順に実行する。

## 変更履歴

- 2026-12-25: 初回登録
