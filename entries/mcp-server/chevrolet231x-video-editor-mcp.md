---
name: "video-editor-mcp"
genre: "mcp-server"
url: "https://github.com/chevrolet231X/video-editor-mcp"
repo: "chevrolet231X/video-editor-mcp"
license: "unknown"
stars: 1
language: "JavaScript"
created: "2026-06-26"
updated: "2026-06-26"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 25
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順や各ツールの実用性は独立検証していない。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136951438597136846"]
fetched_at: "2026-12-26T23:41:20.807831+00:00"
---

# video-editor-mcp

## 出来ること

- READMEでは、メディア情報取得、動画のトリム・結合・形式変換、音声抽出、リサイズ、クロップ、回転・反転、速度・音量調整、フレーム抽出、テキスト・ロゴ重ね、フェード、圧縮、GIF生成の各ツールを提供すると説明している。各ツールは生成ファイルのパスとサイズを返し、出力を次の処理に渡して連結できる。

## 目的・背景

- MCP対応クライアントからFFmpegベースの動画編集操作を呼び出すサーバー。READMEは、サーバーがローカルで動作し、指定したファイルを処理すると説明している。

## 依存関係

- Node.js 18以上、PATHから利用できるffmpegとffprobeが必要。インストール手順はリポジトリ内でnpm installを実行するもの。

## 実行条件

- stdio transportを使う標準MCPサーバー。クライアント側からNode.jsでsrc/index.jsを起動し、任意でMEDIA_DIRを設定する。相対パスはMEDIA_DIR基準（未設定時はサーバー起動ディレクトリ）、絶対パスはそのまま使用される。READMEによれば、MEDIA_DIR自体はアクセス制限のサンドボックスではなく、プロセスのファイル権限が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 18以上、ffmpeg、ffprobeを用意する。2. リポジトリでnpm installを実行する。3. MCPクライアントのstdio設定でnodeを起動コマンドにし、src/index.jsの絶対パスを引数に指定する。必要に応じてMEDIA_DIRに動画フォルダを設定する。

## 変更履歴

- 2026-12-26: 初回登録
