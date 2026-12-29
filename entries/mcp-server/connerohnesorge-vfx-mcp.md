---
name: "vfx-mcp"
genre: "mcp-server"
url: "https://github.com/connerohnesorge/vfx-mcp"
repo: "connerohnesorge/vfx-mcp"
license: "MIT"
stars: 10
language: "Python"
created: "2025-06-23"
updated: "2025-07-21"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2159
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEの開発用clone手順はconneroisu/vfx-mcpを指していますが、identityで確認された対象はconnerohnesorge/vfx-mcpです。 READMEの開発用手順にあるリポジトリURL（conneroisu/vfx-mcp）と、対象リポジトリ（connerohnesorge/vfx-mcp）が異なります。README記載の開発用clone手順は対象リポジトリへの手順として流用できません。PyPI導入手順は記載されていますが、README抜粋から配布版と対象リポジトリの対応は確認できません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:48:53.120239+00:00"
---

# vfx-mcp

## 出来ること

- READMEでは、動画のトリミング・結合・形式変換・解像度変更、音声抽出・追加、FFmpegフィルター適用、再生速度変更、サムネイル生成、動画メタデータ取得を行うMCPサーバーとして説明されています。動画ファイルの一覧やメタデータを扱うResource endpointも記載されています。

## 目的・背景

- READMEは、LLMが標準化されたMCPインターフェースを通じて動画編集操作を実行できるようにするサーバーと説明しています。

## 依存関係

- README記載: FastMCP、ffmpeg-python、FFmpeg。Python 3.13以上がシステム要件です。非Nix環境ではuvの利用が案内されています。

## 実行条件

- README記載の導入方法は、PyPIからの`pip install vfx-mcp`後に`vfx-mcp`を実行する方法、uvを使う開発用手順、Nix開発シェルを使う方法です。Claude Desktop用のMCP設定例も掲載されています。開発用clone先として記載されたGitHub URLは対象リポジトリのURLと異なるため、その手順の対象は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPyPI手順では`pip install vfx-mcp`を実行し、続けて`vfx-mcp`でサーバーを起動します。Claude Desktopから使う場合は、設定の`mcpServers`に`vfx`サーバーとしてコマンド`vfx-mcp`を登録する例が示されています。

## 変更履歴

- 2026-12-29: 初回登録
