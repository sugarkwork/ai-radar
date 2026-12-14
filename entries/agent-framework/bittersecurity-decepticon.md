---
name: "Decepticon"
genre: "agent-framework"
url: "https://github.com/BitterSecurity/Decepticon"
repo: "BitterSecurity/Decepticon"
license: "Apache-2.0"
stars: 11960
language: "Python"
created: "2025-06-06"
updated: "2026-12-13"
forks: 2103
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 333972
archived: false
flags: ["unverified"]
risk_notes: "XBOW 98.08%はREADME掲載のプロジェクト自身によるベンチマーク報告であり、独立検証ではない。READMEは全体をRustへ移植中と説明し、CLIの一部操作について現行mainの未リリース変更と明記しているため、説明とインストール済みリリースの挙動が一致するとは限らない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/yxl44/status/2132030939870224412"]
fetched_at: "2026-12-14T01:38:53.544586+00:00"
---

# Decepticon

## 出来ること

- 公式READMEによると、Decepticonは自律型レッドチームエージェントとして紹介され、ターミナル、ブラウザー、Ghidra、BloodHoundを利用するWebワークスペースを備える。専門ワークロードのBloodHound CE、Sliver C2、REA/Ghidraはオンデマンドで起動する。READMEはXBOW validation-benchmarksで102/104（98.08%）の合格率を報告しているが、これはプロジェクト側の報告である。

## 目的・背景

- READMEはAI主導の脅威環境に対する自律型レッドチームの構築を掲げている。

## 依存関係

- CLIの導入にはDockerとDocker Compose v2が必要。既定の起動ではLiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、sandboxの各ローカルコアサービスを起動する。

## 実行条件

- README記載の対応環境はmacOS（Apple Silicon/Intel）、Linux（amd64/arm64）、Windows（amd64/arm64）。WindowsはPowerShellネイティブまたはWSL2（Ubuntu/Kali）に対応すると記載されている。MCP連携にはDecepticon起動後、Claude CodeまたはCodex側でMCPサーバーを登録する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linux/WSL2では `curl -fsSL https://decepticon.red/install | bash`、続けて `decepticon onboard`、`decepticon` を実行する。Windows PowerShellでは `irm https://decepticon.red/install.ps1 | iex`、続けて `decepticon onboard`、`decepticon` を実行する。Claude CodeまたはCodex連携は起動後に `claude mcp add --scope user decepticon -- decepticon mcp serve` または `codex mcp add decepticon -- decepticon mcp serve` を実行し、`decepticon skill install` で操作ガイドを追加する。README掲載の手順であり、この環境での実行確認は行っていない。

## 変更履歴

- 2026-12-14: 初回登録
