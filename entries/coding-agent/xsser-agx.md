---
name: "agx"
genre: "coding-agent"
url: "https://github.com/xsser/agx"
repo: "xsser/agx"
license: "MIT"
stars: 812
language: "Python"
created: "2026-12-12"
updated: "2026-12-17"
forks: 88
open_issues: 4
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 11845
archived: false
flags: ["unverified"]
risk_notes: "「利用枠を2倍にする」効果はREADMEおよび投稿者の説明に基づく主張で、独立した動作・利用枠の検証は未確認。README本文の提供範囲では依存関係と対応OSごとの実行条件を確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2133151684004331624"]
fetched_at: "2026-12-26T02:43:22.873802+00:00"
---

# agx

## 出来ること

- READMEでは、Gemini Web AgentをローカルおよびリモートのMCPサーバーとして利用し、AntigravityのSubagentへタスクを委譲する方法を説明している。OpenAI・Anthropic・Gemini/Vertex AI互換のゲートウェイ、IDE/CLIのモデル選択への接続、Tailscale Funnel経由のHTTPS MCP、ターミナルTUIとCLIも案内されている。利用枠を2倍にするという説明はREADMEの主張であり、独立検証は未確認。

## 目的・背景

- READMEによると、IDE/CLI側の利用枠とGemini Web Agentのサンドボックスには別々の利用枠があり、agxはWeb Agent側をMCPサーバーとして接続して、重い作業をSubagentへ委譲する構成を提供する。利用枠の分離や節約効果はREADMEの説明であり、独立確認は未確認。

## 依存関係

- 提供されたREADME本文の範囲では、必要な依存パッケージやバージョンを確認できない。

## 実行条件

- READMEには`./install.sh`、`agx login`、`agx mcp-agent install`を使う導入例がある。macOS/LinuxではローカルChromiumブラウザーのセッションを自動スキャンするとし、Windowsでは`agx login --cdp-login`を案内している。Tailscale Funnelを使うリモートHTTPS接続例もある。提供された本文の範囲では、対応OSや必要な実行環境の全条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリで`./install.sh`を実行して`agx --help`を確認し、`agx login`でログインする。続けて`agx mcp-agent install`を実行すると、Gemini Web用のモデル選択項目とSubagentを生成し、MCPサーバーを登録する。

## 変更履歴

- 2026-12-26: 初回登録
