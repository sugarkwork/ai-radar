---
name: "Godot-MCP"
genre: "mcp-server"
url: "https://github.com/IvanMurzak/Godot-MCP"
repo: "IvanMurzak/Godot-MCP"
stars: 466
forks: 42
open_issues: 8
size_kb: 26507
language: "C#"
created: "2026-06-04"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2124095487112278202"]
fetched_at: "2026-12-26T11:28:23.167900+00:00"
---

# Godot-MCP

## 出来ること

- MCPクライアントからGodotエディターに接続し、シーン、ノード、リソース、スクリプトの読み書きができます。C#のビルドとコンパイラーエラーの取得、GDScriptの解析・コンパイル診断、ビューポート・カメラ・単独ノードのスクリーンショット取得に対応。クエリによる編集は一括適用され、1回のCtrl+Zで取り消せるとREADMEに記載されています。

## 目的・背景

- AIエージェントをGodotエディターに接続するアドオンです。エージェントはMCP経由でサーバーに接続し、サーバーがエディター内のアドオンへ接続します。ローカルサーバーまたはai-game.devのリレーを利用できます。

## 依存関係

- Godot .NET版、.NET SDK 10（推奨。8もサポート）が必要です。GDScript主体のプロジェクトでもアドオンがC#製のため、C#ソリューションの作成とアドオンのNuGet参照が必要です。任意のgodot-cliにはNode.js 22.14以降が必要です。

## 実行条件

- README記載の対応環境はWindows、macOS、Linux。Godot 4.3〜4.8の.NETエディターを対象としています。ローカル接続はアカウントなしで利用でき、クラウド接続ではサインインが必要です。

対応言語: READMEの利用者向けドキュメントは英語、中国語、日本語、スペイン語、ペルシア語、ヒンディー語、アラビア語で案内されています。エージェント機能自体の自然言語対応範囲はREADMEで明示されていません。（出典: https://github.com/IvanMurzak/Godot-MCP）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.14以降を用意し、`npm install -g godot-cli`でCLIを導入します。`godot-cli install-plugin ./MyGodotProject`でプロジェクトにアドオンとNuGet参照を追加します。次にREADMEのQuick startに従い、ローカル接続またはクラウド接続を設定してMCPクライアントを接続します。

## 変更履歴

- 2026-12-26: 初回登録
