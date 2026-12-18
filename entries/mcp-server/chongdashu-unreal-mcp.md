---
name: "Unreal MCP"
genre: "mcp-server"
url: "https://github.com/chongdashu/unreal-mcp"
repo: "chongdashu/unreal-mcp"
license: "unknown"
stars: 2172
language: "C++"
created: "2025-03-28"
updated: "2025-04-22"
forks: 357
open_issues: 41
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 230
archived: false
flags: ["unverified"]
risk_notes: "READMEではAPI・機能・実装が大きく変更される可能性、機能の未完成・不安定さ、文書の古さや不足を挙げ、本番利用を推奨していない。投稿の「actors、lights、camerasをspawn」という説明はREADME記載の機能と整合するが、投稿の「production studio」という表現はREADMEのExperimental状態・本番利用非推奨と異なる。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Y0urDumble/status/2133611052323541323"]
fetched_at: "2026-12-18T14:08:44.455283+00:00"
---

# Unreal MCP

## 出来ること

- READMEによると、Unreal EngineをAIアシスタントからMCP経由で操作し、アクターの作成・削除・変形・検索、Blueprintやノードグラフの作成・編集、ビューポート操作を行うためのツールを提供する。作者は自然言語コマンドでこれらの操作ができると説明している。

## 目的・背景

- Cursor、Windsurf、Claude DesktopなどのMCPクライアントからUnreal Engineを操作することを目的とする。READMEはプロジェクトをExperimentalとし、機能の不完全さや不安定さの可能性を明記している。

## 依存関係

- README記載の前提はUnreal Engine 5.5以降、Python 3.12以降、MCPクライアント。PythonサーバーはFastMCPを使用し、Unreal EngineプラグインとTCPポート55557で接続する。

## 実行条件

- README記載の導入方法は、同梱のUE 5.5 Blank Starter Projectを生成・ビルドする方法と、既存プロジェクトへUnrealMCPプラグインをコピーして有効化・ビルドする方法。Pythonサーバーの詳細なセットアップはPython/README.mdを参照するよう案内されている。MCPクライアント側にはREADME例のJSON設定を登録する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのサンプルプロジェクト手順: .uprojectを右クリックしてVisual Studioプロジェクトファイルを生成し、.slnを開いてDevelopment Editorを選択してビルドする。既存プロジェクトではMCPGameProject/Plugins/UnrealMCPをPluginsフォルダーへコピーし、EditorのPlugins画面で有効化して再起動後、プロジェクトファイルを生成してビルドする。Pythonサーバーとクライアント設定の詳細はREADME内のPython/README.mdおよびmcp.jsonの案内を参照。

## 変更履歴

- 2026-12-18: 初回登録
