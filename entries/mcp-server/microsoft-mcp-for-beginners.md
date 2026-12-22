---
name: "MCP for beginners"
genre: "mcp-server"
url: "https://github.com/microsoft/mcp-for-beginners"
repo: "microsoft/mcp-for-beginners"
license: "MIT"
stars: 17923
language: "Python"
created: "2025-04-04"
updated: "2026-12-21"
forks: 5735
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3233882
archived: false
flags: ["unverified"]
risk_notes: "READMEは2026-07-28仕様を対象としています。明記された自動チェックは特定コミットの60ジョブで、全レッスンのコード実行やライブサービス、サインイン、GUIツールの動作までは確認していません。翻訳版は英語の更新に遅れる場合があります。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122351270803423328"]
fetched_at: "2026-12-22T04:13:37.066673+00:00"
---

# MCP for beginners

## 出来ること

- MCPのホスト、クライアント、サーバーとその機能、ステートレスなリクエストモデル、サーバーの構築・テスト・接続、セキュリティ、実用例や発展的なパターンを学ぶ教材です。READMEには.NET（C#）、Java、TypeScript、JavaScript、Rust、Pythonの例があると記載されています。

## 目的・背景

- MCPを使ったモジュール式でスケーラブルかつ安全なAIワークフローを学ぶための、実例を含むオープンソースカリキュラムです。

## 依存関係

- クイックスタートではGit、Visual Studio Code、npmを含むNode.js 26.14.0 LTSを要求しています。TypeScriptの最初のサーバー例をビルドする手順です。

## 実行条件

- 基本的なプログラミング知識が前提です。READMEのクイックスタートはリポジトリをcloneし、TypeScriptサンプルのディレクトリでnpm ciとnpm run buildを実行する流れです。Inspectorで試す場合は、README記載の脆弱性情報を踏まえpatched Inspector 2.18.0を使い、modern protocolを選んでaddツールに1と2を渡します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneしてVS Codeで開きます。`cd 03-GettingStarted/01-first-server/solution/typescript`、`npm ci`、`npm run build`の順に実行します。続いてサンプルの説明に沿って`npm run inspector`を起動し、patched Inspector 2.18.0でmodern protocolを選択して接続、`add`に`1`と`2`を渡します。READMEは期待される結果を3と説明しています。

## 変更履歴

- 2026-12-22: 初回登録
