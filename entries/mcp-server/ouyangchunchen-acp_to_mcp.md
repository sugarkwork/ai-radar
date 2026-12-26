---
name: "ACP to MCP Gateway"
genre: "mcp-server"
url: "https://github.com/Ouyangchunchen/ACP_TO_MCP"
repo: "Ouyangchunchen/ACP_TO_MCP"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 187
archived: false
flags: ["unverified"]
risk_notes: "READMEは、Doubao CLI 2.41.1が ask_risky でゲートウェイの承認・ファイルインターフェースを呼ばずにファイル操作やコマンド実行を行ったと報告している。plan と allowed_directories では内部ツールを隔離できないとの記載がある。これはREADME記載の実測報告であり、独立検証ではない。初回は独立した作業ディレクトリを使い、強い隔離には低権限アカウントまたはシステムサンドボックスが必要とされる。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136855990595449092"]
fetched_at: "2026-12-26T19:18:44.171357+00:00"
---

# ACP to MCP Gateway

## 出来ること

- MCPクライアントからACP v1対応のCLIを呼び出し、タスクの開始・状態確認・結果取得・追問・キャンセルを行える。SQLiteを使ってセッションとタスクを管理し、クライアント切断後も独立したworkerがタスクを処理する構成。Doubao CLI用アダプターを同梱し、他のACP v1対応CLIも接続できるとREADMEに記載されている。

## 目的・背景

- MCPクライアントからローカルのACP対応CLIを利用し、タスクを継続管理するためのゲートウェイ。READMEでは、タスクIDを保存してクライアント再接続後に結果を取得し、同じセッションで追問する例を示している。

## 依存関係

- README記載ではNode.js 22.13.0以上が必要で、第三者npm依存はない。Doubao CLIを使う場合は、別途インストールとログインが必要。

## 実行条件

- READMEの案内対象はWindowsで、コマンド例はPowerShell。MCPクライアントはローカルのstdioプロセスを起動できる必要がある。READMEには、設定ファイル、タスクデータ、ログにプロンプト・出力・ツール呼び出し・パスが保存されると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、Node.jsのバージョンを確認し、Mock AgentのMCPプロトコルテストを実行する。次にDoubao CLIをインストールしてログインし、設定テンプレートから `config/agents.json` を作成して `default_cwd` と `allowed_directories` を設定する。`list-agents` と `doctor --agent doubao` で設定とACP接続を確認した後、MCPクライアントにstdioサーバー設定を追加する。`agent_run` で実タスクを試す場合はアカウントの利用枠を消費するとREADMEに記載されている。

## 変更履歴

- 2026-12-26: 初回登録
