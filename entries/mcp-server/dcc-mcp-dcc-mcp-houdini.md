---
name: "DCC Buddy for Houdini"
genre: "mcp-server"
url: "https://github.com/dcc-mcp/dcc-mcp-houdini"
repo: "dcc-mcp/dcc-mcp-houdini"
license: "MIT"
stars: 22
language: "Python"
created: "2026-05-24"
updated: "2026-12-27"
forks: 2
open_issues: 8
commits_30d: 32
commit_cadence: "daily"
commits_90d: 100
size_kb: 73898
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137617079595581704"]
fetched_at: "2026-12-29T03:49:53.220465+00:00"
---

# DCC Buddy for Houdini

## 出来ること

- Houdini内にMCP Streamable HTTPサーバーを組み込み、Houdiniのシーンやノードをエージェントから扱うためのアダプターです。READMEには、シーン検査、ノード作成、HDA実行、自動化向けのスキル、Houdini Python（hython）での実行、対話UIスレッドへのディスパッチが記載されています。

## 目的・背景

- DCC BuddyのHoudini用ホストアダプターとして、MCP経由でHoudini固有のツールをエージェントに公開します。

## 依存関係

- READMEには個別の依存パッケージ一覧やバージョン固定の記載はありません。

## 実行条件

- READMEには対話セッションでのUIスレッドディスパッチと、エディターを開かずにHoudiniのhythonインタープリターで動かす方法が記載されています。必要なHoudini版などの詳細条件は、このREADMEの該当記載からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Houdiniを起動し、公式DCC Buddy Agent Skillを導入します。CodexではREADME記載のコマンド `codex plugin marketplace add dcc-mcp/dcc-mcp-agent-plugins` と `codex plugin add dcc-mcp@dcc-mcp` を使います。2. Houdiniでアダプターを有効にします。3. `dccmcp list` を実行し、実行中インスタンスに `dcc_type=houdini` が含まれることを確認します。4. エージェントに `Use dcc-mcp to inspect the current Houdini scene.` と依頼します。

## 変更履歴

- 2026-12-29: 初回登録
