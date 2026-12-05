---
name: "MCP for Unity"
genre: "mcp-server"
url: "https://github.com/CoplayDev/unity-mcp"
repo: "CoplayDev/unity-mcp"
license: "MIT"
stars: 16172
language: "C#"
created: "2025-03-18"
updated: "2026-11-17"
forks: 1651
open_issues: 130
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 100
size_kb: 46046
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Y0urDumble/status/2119793194435027220"]
fetched_at: "2026-11-25T08:22:28.600302+00:00"
---

# MCP for Unity

> 出典の確認日時: 2026-11-25 08:21 UTC ～ 2026-11-25 08:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Unity EditorをMCPクライアントから操作し、シーンやGameObjectの作成、C#スクリプト編集、アセット管理、テスト実行、プロファイリング、ビルドなどを行う。READMEは50のMCPツールエントリポイントを掲載していると説明している。

## 目的・背景

- LLMとUnity EditorをModel Context Protocol（MCP）で接続し、自然言語によるUnityアプリ制作やゲーム開発ワークフローの自動化を支援する。

## 依存関係

- README記載の導入要件はUnity 2021.3 LTS～6.xとPython 3.10以降（uv経由）。MCPクライアントが必要。

## 実行条件

- READMEでは、Claude Desktop／Code、Cursor、VS Code、Windsurf、Cline、Gemini CLIなど任意のMCPクライアントで利用可能と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのPackage Managerで「Add from git URL」を選び、`https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`を追加する。次に「Window → MCP for Unity → Configure All Detected Clients」でクライアントを設定し、MCPクライアントから操作を依頼する。

## 変更履歴

- 2026-12-05: 初回登録
