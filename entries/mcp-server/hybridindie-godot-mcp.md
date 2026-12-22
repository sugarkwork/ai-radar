---
name: "Godot Editor MCP"
genre: "mcp-server"
url: "https://github.com/hybridindie/godot-mcp"
repo: "hybridindie/godot-mcp"
stars: 99
forks: 12
open_issues: 2
size_kb: 13801
language: "Python"
created: "2026-06-01"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 83
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135352161286430927"]
fetched_at: "2026-12-22T16:46:29.248140+00:00"
---

# Godot Editor MCP

## 出来ること

- 公式READMEによると、MCP経由で稼働中のGodotエディターを操作する。シーンツリー、選択ノード、プロジェクト設定の確認、ノード・スクリプト・シグナルのシーン変更、GDScript編集と構文エラー確認、ゲーム実行、ライブプレイセッション制御、入力シミュレーション、リプレイ記録、スクリーンショット、性能プロファイル、ビルド出力、静的解析、シーン横断リファクタリングに対応すると説明されている。READMEは、シーンやプロジェクトの変更がエディターAPIを通り、Undoスタックに加わるとも説明している。これらはREADME上の機能説明であり、個別環境での動作を独立に確認した結果ではない。

## 目的・背景

- READMEでは、ゲーム固有の知識を持たずGodotを扱う汎用MCPサーバーとして説明されている。構成はAIクライアントからstdioまたはHTTPでFastMCPサーバーへ接続し、WebSocket経由でGodotアドオンが稼働中のエディターにつながる。

## 依存関係

- README記載の前提はGodot 4.4以上、Python 3.11以上、パッケージマネージャーuv（推奨）。推奨Godotは4.8 stable、Pythonは3.13。

## 実行条件

- サーバーとGodotアドオンを組み合わせる。アドオンをプロジェクトに配置してGodotの Project → Project Settings → Plugins → Godot Editor MCP - Addon で有効化し、MCPクライアントを設定する。アドオンは既定で ws://127.0.0.1:9080 に接続するとREADMEにある。安定版はGodot 4.4–4.8、Godot 4.8で検証済みと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動セットアップ手順：1) `pip install godot-editor-mcp` で安定版サーバーを入れる（ベータは `pip install --pre godot-editor-mcp`）。2) GitHub ReleasesのアドオンZIPをプロジェクトへ展開し、Godotのプラグイン設定で有効にする。サーバーとアドオンは対応する同じリリース系列を使う。3) `godot-editor-mcp config --client opencode --write` などでMCPクライアント設定を作成する。これは公式README掲載の手順であり、ここでは実行・再現確認していない。

## 変更履歴

- 2026-12-22: 初回登録
