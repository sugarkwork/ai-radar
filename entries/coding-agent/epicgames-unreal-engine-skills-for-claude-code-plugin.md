---
name: "Unreal Engine Skills for Claude Code"
genre: "coding-agent"
url: "https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin"
repo: "EpicGames/unreal-engine-skills-for-claude-code-plugin"
license: "MIT"
stars: 2235
language: "Shell"
created: "2026-06-08"
updated: "2026-10-27"
forks: 252
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 75
archived: false
flags: ["unverified"]
risk_notes: "MCPツールは実行中のUnreal Editorに広範なアクセスを持ち、Python実行ツールはプロジェクトの変更・移動・削除を行えるとREADMEが注意しています。同一マシン上の同一ユーザー権限のプロセスはlocalhostのMCPサーバーへ接続可能とも記載されています。実機での動作は独立検証していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135644317322801604"]
fetched_at: "2026-12-24T00:00:35.549082+00:00"
---

# Unreal Engine Skills for Claude Code

## 出来ること

- Claude CodeからMCP経由でUnreal Editorを操作するためのスキルと、Unreal EngineプロジェクトのコンテキストをClaude Codeに伝えるSessionStartフックを含みます。READMEは30以上のtoolsetsを通じた数百のツールを説明し、アクター、Blueprint、アセット、マテリアル、アニメーション、Sequencer、VFX、UI、テストなどの操作領域を挙げています。

## 目的・背景

- Unreal EditorのツールをMCP経由でClaude Codeから利用するためのプラグインです。ツール実行にはEditorの起動とMCPサーバーの起動が必要です。

## 依存関係

- Unreal EditorでModelContextProtocolプラグインとAllToolsetsプラグインを有効にします。SessionStartフックにはPATH上のbashが必要で、WindowsではGit BashまたはWSLを利用します。

## 実行条件

- README記載の対応環境はmacOS、Linux、Windows（Git BashまたはWSL）です。WindowsのネイティブPowerShell環境でbashがPATH上にない場合、SessionStartフックは動作しませんが、READMEによればMCPツール自体は利用できます。MCPサーバーの既定ポートは8000、URLパスは/mcpです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで`/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official`を実行します。公式マーケットプレイスがない場合は先に`/plugin marketplace add anthropics/claude-plugins-official`を実行します。Unreal Editorを起動し、コンソールで`ModelContextProtocol.StartServer`を実行してMCPサーバーを起動します。必要に応じて`ModelContextProtocol.GenerateClientConfig ClaudeCode`でクライアント設定を生成します。Claude Codeで`/mcp`を開き、`unreal-mcp`の接続状態を確認できます。

## 変更履歴

- 2026-12-24: 初回登録
