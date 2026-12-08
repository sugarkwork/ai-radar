---
name: "Crucible (旧称 67js)"
genre: "3d-motion"
url: "https://github.com/codepawl/crucible"
repo: "codepawl/crucible"
license: "MIT"
stars: 1156
language: "JavaScript"
created: "2026-10-08"
updated: "2026-12-08"
forks: 114
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 343737
archived: false
flags: ["unverified"]
risk_notes: "投稿の「23 MCP tools」という数は、添付READMEでは確認できません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/RoundtableSpace/status/2120973657107579257"]
fetched_at: "2026-12-08T13:48:45.581581+00:00"
---

# Crucible (旧称 67js)

## 出来ること

- 公式READMEによると、Web向けのリアルタイム3Dエンジンで、WebGL2ラスタライザー、パストレーサー、地形・植生・キャラクター・液体・車両・メディア出力のアドオン、MCPサーバーを備えます。エージェントはMCPサーバーを通じてJSON形式のシーンレシピ、ライト、フォグ、GLBアセット、モーションを扱い、PNGプレビューや静止画・MP4のレンダリングジョブを利用できます。これらはREADMEに記載された機能説明で、独立した動作検証ではありません。

## 目的・背景

- READMEは、エージェントがジオメトリやモディファイア、照明、チェック、書き出しなどの技術的設定を担い、デザイナーが構図・形状・照明・素材を調整する用途を説明しています。READMEによると、シーンは各パーツのジオメトリ・行列・マテリアルを持つデータとして表現されます。

## 依存関係

- README記載では、npmパッケージはESMで、MCPサーバーにはローカルのChromeが必要です。GPUバックエンドはChrome上のハードウェアWebGL2を使い、GPUがない環境ではCPUバックエンドを使う手順があります。

## 実行条件

- READMEはNode.js 20.19以降を要求しています。GlazeとWebGL2パストレーサーにはWebGL2対応ブラウザー、WebGPUバックエンドにはWebGPUが必要と記載されています。MCPサーバーの起動例は `npx crucible-mcp --backend gpu --memory 192` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動インストール例は `npm install crucible@npm:@codepawlhq/crucible`。エージェント向けには、ガイドを先に読む指示とMCP接続用のプロンプト例が掲載されています。MCPサーバーは `npx crucible-mcp --backend gpu --memory 192` で起動できます。READMEは、サーバーが任意コードとリモートアセットURLを受け付けないとも説明しています。

## 変更履歴

- 2026-12-08: 初回登録
