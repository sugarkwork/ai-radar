---
name: "Local Handoff MCP"
genre: "mcp-server"
url: "https://github.com/FURUYAN1234/local-handoff-mcp"
repo: "FURUYAN1234/local-handoff-mcp"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-23"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 29
size_kb: 557
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/FURUYAN123456/status/2132267674663281104"]
fetched_at: "2026-12-27T00:32:59.986438+00:00"
---

# Local Handoff MCP

## 出来ること

- 同じPC上でAI開発エージェントを切り替える際、作業フォルダーに保存された目的、完了した作業、担当、次の操作を確認して続行できます。チェックポイントはローカルのSQLiteに保存されます。READMEにはCodex、Antigravity、Claude Code、OpenCode、Strata、Muse Codeの接続状況確認、MCP登録、チェックポイント保存、引き継ぎ履歴の参照などが記載されています。

## 目的・背景

- 同じプロジェクトを複数のAI開発エージェントで続けるときに、目的や進捗、次の作業を共有するためのローカル引き継ぎツールです。

## 依存関係

- READMEには、チェックポイント保存にSQLiteを使用するとあります。Gitメタデータの取得には利用可能な場合Git for Windowsを使います。

## 実行条件

- 新規インストールの既定はWindows x64です。初回起動時にPython.orgから専用Pythonを取得し、整合性を確認します。WSL版を新規に使う場合はUbuntuとPython 3.11以上が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからZIPを取得して展開し、Install.batを実行して作業フォルダーを登録します。管理画面はDashboard.batから開きます。接続するAIクライアントごとに管理画面からMCPを登録し、プロジェクトでチェックポイントを保存して引き継ぎます。

## 変更履歴

- 2026-12-27: 初回登録
