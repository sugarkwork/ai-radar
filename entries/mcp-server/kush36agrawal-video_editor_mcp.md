---
name: "Video Editor MCP Server"
genre: "mcp-server"
url: "https://github.com/Kush36Agrawal/Video_Editor_MCP"
repo: "Kush36Agrawal/Video_Editor_MCP"
license: "unknown"
stars: 54
language: "Python"
created: "2025-01-04"
updated: "2025-01-04"
forks: 12
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:48:53.947212+00:00"
---

# Video Editor MCP Server

## 出来ること

- READMEによると、MCPツール `execute_ffmpeg` でFFmpeg操作を実行する。動画のトリミング、結合、形式変換、速度変更、音声追加・抽出、字幕追加、基本的な映像フィルターを例として挙げている。

## 目的・背景

- 自然言語による指示をFFmpeg操作につなぎ、動画編集を行うMCPサーバーとして説明されている。

## 依存関係

- README記載の前提はFFmpeg、Python 3.9以上、Pythonパッケージ `mcp` と `httpx`。Claude Desktopとの連携例では `uv` を使う。

## 実行条件

- FFmpegをインストールしてPATHから利用できるようにする。READMEにはmacOS、Windows、Ubuntu/Debian向けのインストール例がある。Claude Desktopの設定ファイルに `video-editor` サーバーを登録し、`uv run video-editor` を起動コマンドとして指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. FFmpegをインストールしてPATHに通す。2. READMEの例に従い `uv add video-editor` を実行する。3. Claude Desktopの設定ファイルに、README掲載の `video-editor` サーバー設定（command: `uv`、args: `["run", "video-editor"]`）を追加する。4. Claude Desktopから、動画のトリミングや形式変換などを依頼する。

## 変更履歴

- 2026-12-29: 初回登録
