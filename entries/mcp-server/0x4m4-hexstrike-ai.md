---
name: "HexStrike AI MCP Agents"
genre: "mcp-server"
url: "https://github.com/0x4m4/hexstrike-ai"
repo: "0x4m4/hexstrike-ai"
license: "MIT"
stars: 16165
language: "Python"
created: "2025-07-10"
updated: "2026-08-03"
forks: 3317
open_issues: 141
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2175
archived: false
flags: ["unverified"]
risk_notes: "README入力ではサーバーの接続先URLが非公開扱いで省略されているため、記載されたヘルス確認、API確認、クライアント設定の接続先は再現できない。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AIFutureWire/status/2134583372525568024"]
fetched_at: "2026-12-21T03:14:22.456628+00:00"
---

# HexStrike AI MCP Agents

## 出来ること

- 公式READMEは、Claude、GPT、CopilotなどのAIエージェントをMCP経由で接続するサイバーセキュリティ自動化プラットフォームと説明している。READMEによると、意思決定エンジンによるツール選択やパラメーター調整、12以上のAIエージェント、150以上のセキュリティツールを備える。これらはREADME上の機能説明であり、独立した動作確認や効果測定は行っていない。

## 目的・背景

- READMEでは、AIエージェントからセキュリティ評価を実行し、脆弱性情報やレポートを扱うためのMCPプラットフォームとして紹介されている。

## 依存関係

- READMEの導入手順ではPython 3.8以上、仮想環境、`requirements.txt`に記載されたPython依存関係を使う。セキュリティツール群は別途インストールする手順が記載され、Browser Agent向けにはChromeまたはChromiumと対応ドライバーが挙げられている。

## 実行条件

- READMEに記載された基本手順は、リポジトリをcloneし、仮想環境を作成して有効化し、`pip3 install -r requirements.txt`を実行した後、`python3 hexstrike_server.py`でサーバーを起動する。オプションとして`--debug`と`--port 8888`が記載されている。AIクライアント連携例としてClaude Desktop/CursorとVS Code Copilotの設定がある。入力されたREADMEでは接続先URLが省略されているため、設定例の完全な再現には不足がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例: `git clone https://github.com/0x4m4/hexstrike-ai.git`、`cd hexstrike-ai`、`python3 -m venv hexstrike-env`、仮想環境を有効化、`pip3 install -r requirements.txt`、`python3 hexstrike_server.py`の順に実行する。Linux/macOSの有効化例は`source hexstrike-env/bin/activate`、Windowsの例は`hexstrike-env\Scripts\activate`。実機での動作は未検証。

## 変更履歴

- 2026-12-21: 初回登録
