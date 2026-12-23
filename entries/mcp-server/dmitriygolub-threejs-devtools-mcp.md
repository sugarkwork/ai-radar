---
name: "threejs-devtools-mcp"
genre: "mcp-server"
url: "https://github.com/DmitriyGolub/threejs-devtools-mcp"
repo: "DmitriyGolub/threejs-devtools-mcp"
stars: 158
forks: 15
open_issues: 2
size_kb: 2138
language: "TypeScript"
created: "2026-03-15"
updated: "2026-10-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/aifindr/status/2122813962437927054"]
fetched_at: "2026-12-23T07:46:34.790647+00:00"
---

# threejs-devtools-mcp

## 出来ること

- Three.jsのシーンをブラウザー経由で調査し、マテリアル、照明、カメラなどの変更をライブプレビューできる。pending_changesは変更前後とコード例を返し、revert_changesはブラウザー上の変更を取り消す。web_auditによるサイト診断、capture_framesによるフレーム収録、Playwright向け連携もREADMEに記載されている。

## 目的・背景

- 作者は、Three.jsの描画状態をAIクライアントから調査し、試した変更をソースコードへ反映する用途を説明している。通常のThree.jsとReact Three Fiber、WebGLRendererとWebGPURendererへの対応を記載。ライブプレビューはページ再読み込みで失われる。

## 依存関係

- READMEの導入例ではnpxを使用する。ブラウザーとWebSocketブリッジを利用する。Three.jsの開発サーバーを起動して使用する。

## 実行条件

- READMEによるとブラウザーのタブを開いたままにする必要がある。Claude Code、Claude Desktop、Cursor、Windsurf、VS Code、OpenCode向け設定例がある。OSと必要なNode.jsのバージョンは添付READMEに明記されていない。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Codeで `claude mcp add threejs-devtools-mcp -- npx threejs-devtools-mcp` を設定する。
2. Three.jsプロジェクトの開発サーバーを通常どおり起動する（例 `npm run dev`）。
3. MCPサーバーが開くブラウザーのタブを維持する。
4. AIに「show me the scene tree」と依頼する。見た目を試す場合は変更を依頼し、保存する際は「keep it」と依頼する。

## 変更履歴

- 2026-12-23: 初回登録
