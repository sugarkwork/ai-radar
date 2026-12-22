---
name: "Windows-MCP"
genre: "mcp-server"
url: "https://github.com/CursorTouch/Windows-MCP"
repo: "CursorTouch/Windows-MCP"
license: "MIT"
stars: 13128
forks: 1403
open_issues: 73
size_kb: 13999
language: "Python"
created: "2025-05-13"
updated: "2026-12-14"
archived: false
commits_30d: 59
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134287893732462638"]
fetched_at: "2026-12-21T19:27:09.860873+00:00"
---

# Windows-MCP

## 出来ること

- 公式READMEによると、WindowsのUI要素との対話、アプリの起動、ウィンドウ操作、キーボード・マウス入力、ウィンドウやUI状態の取得などを行うMCPサーバー。READMEは、ブラウザー自動化向けにChrome、Edge、FirefoxでState-Toolの`use_dom=True`モードを説明している。

## 目的・背景

- AIエージェントとWindows OSをつなぎ、ファイル操作、アプリ制御、UI操作、QAテストなどに利用することを目的とする、と公式READMEに記載されている。

## 依存関係

- 公式READMEの前提条件はPython 3.14以上とUV（パッケージマネージャー）。初回起動では`pyproject.toml`記載の依存関係のインストールに1〜2分かかる場合があるとされる。

## 実行条件

- 公式READMEが対象としているOSはWindows 10およびWindows 11。現在のパッケージにはPython 3.14以上が必要で、READMEはそれ以前のWindowsを現在のインストール対象外としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UVを用意し、サーバーを起動する場合は`uvx windows-mcp serve`を実行する。Claude Desktopでは設定ファイルの`mcpServers`に`windows-mcp`を追加し、`command`を`uvx`、`args`を`["windows-mcp", "serve"]`に設定する。設定後はClaude Desktopを再起動する。ソースから設定する手順やHTTP transportの起動例も公式READMEに掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
