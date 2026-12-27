---
name: "Unreal MCP"
genre: "mcp-server"
url: "https://github.com/IvanMurzak/Unreal-MCP"
repo: "IvanMurzak/Unreal-MCP"
license: "Apache-2.0"
stars: 74
language: "C++"
created: "2026-06-10"
updated: "2026-12-27"
forks: 12
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18177
archived: false
flags: ["unverified"]
risk_notes: "READMEが機能として説明する内容であり、ここで独立した実機検証はしていない。効率に関する数値はREADMEが引用するRQL評価の結果で、Unreal MCP全体の独立評価ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Dadiefz/status/2131454058032718057"]
fetched_at: "2026-12-27T16:35:01.361060+00:00"
---

# Unreal MCP

## 出来ること

- READMEによると、MCP対応AIエージェントからUnreal Editorを操作し、アクターやレベルの編集、BlueprintとC++の作成・コンパイル、エディターPythonの実行、スクリーンショット取得、Fabコンテンツの検索・追加などを行える。RQLによるアクター・アセット・レベルの照会と変更、Control Rigなどの拡張機能、実行中ゲームを操作するRuntime modeも記載されている。

## 目的・背景

- Unreal EditorをMCP経由でAIエージェントに接続するツール。READMEでは、エディター内の操作やコンパイル結果をエージェントに返し、反復作業を行う用途を説明している。

## 依存関係

- README記載の構成では、Unreal Editor内のC++プラグイン、.NET MCPホストのsidecar（unreal-mcp-bridge）、およびクラウドのai-game.devまたはセルフホストのGameDev-MCP-Serverを利用する。

## 実行条件

- READMEではUnreal Engine 5.5〜5.9 PreviewとC++プロジェクトが必要とされている。sidecarのビルド対象OSはWindows x64、macOS（Intel/Apple silicon）、Linux x64。READMEはリリースの検証対象としてWindowsのUE 5.5〜5.9とmacOSのUE 5.7、5.8を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要に沿うと、対応するUnreal EngineのC++プロジェクトでプラグインとsidecarを導入し、MCPクライアントを接続する。READMEはGitHub ReleasesおよびFabを配布先として案内している。具体的な導入コマンドやクライアント設定は、提供されたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
