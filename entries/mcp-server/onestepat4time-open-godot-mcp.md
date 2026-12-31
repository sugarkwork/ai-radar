---
name: "Open Godot MCP"
genre: "mcp-server"
url: "https://github.com/OneStepAt4time/open-godot-mcp"
repo: "OneStepAt4time/open-godot-mcp"
license: "MIT"
stars: 1
language: "GDScript"
created: "2026-07-12"
updated: "2026-07-19"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 34057
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2137971915113562232"]
fetched_at: "2026-12-31T11:09:29.300502+00:00"
---

# Open Godot MCP

## 出来ること

- READMEによると、MCP対応アシスタントからGodotのシーンやノードを調査・編集し、GDScriptを書いてアタッチし、ゲーム実行や入力シミュレーション、3Dカメラ照会、エディター画面のキャプチャを行える。エディターのエラー、ログ、シーン変更、再生状態などの通知も扱う。READMEは84ツールを掲載し、シーン操作、スクリプト、UI、タイルマップ、アニメーション、ナビゲーション等を挙げている。これらはREADME上の機能説明で、独立した動作確認ではない。

## 目的・背景

- Godotエディターの操作をMCP対応アシスタントから行うための、Rust製MCPサーバーとGodotプラグイン。READMEでは、変更をGodotのEditorUndoRedoManagerに登録すること、エディターのイベントをアシスタントへ通知すること、エディター内で物理クエリを実行できることを特徴として説明している。

## 依存関係

- README記載の前提はGodot 4.3以降とMCP対応クライアント。サーバーはRust製のビルド済みバイナリを利用でき、ソースからビルドする場合にRust toolchainが必要。

## 実行条件

- READMEはWindows、macOS（x86_64/ARM）、Linux向けのバイナリを案内している。Godotプラグインは有効化後、localhostの127.0.0.1:6505でWebSocketサーバーを起動する。ポートは--godot-portで変更可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) GitHubのlatest releaseからopen-godot-mcp-plugin.zipを取得してプロジェクトのaddons/へ展開し、Project Settings → Pluginsで有効化する。2) 利用環境向けのRustサーバーバイナリを取得するか、リポジトリでcargo build --releaseを実行する。3) MCPクライアントの設定ファイルにサーバー実行ファイルのパスを登録する。4) プラグインを有効にしたGodotプロジェクトを開き、アシスタントのセッションを開始する。

## 変更履歴

- 2026-12-31: 初回登録
