---
name: "ShipSwift"
genre: "coding-agent"
url: "https://github.com/signerlabs/ShipSwift"
repo: "signerlabs/ShipSwift"
license: "MIT"
stars: 3305
language: "Swift"
created: "2025-12-15"
updated: "2026-11-12"
forks: 189
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 41840
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135306207393132822"]
fetched_at: "2026-12-22T17:38:12.473010+00:00"
---

# ShipSwift

## 出来ること

- READMEでは、SwiftUIのアニメーション、チャート、UIコンポーネントなどをAIコーディングツールから利用する方法を案内している。作者は、AIにコンポーネントやスキル、コンテキストを提供しアプリ開発に使えると説明している。品質や実用性は独立に確認されていない。

## 目的・背景

- AIがSwiftUIアプリを作る際に利用できるコンポーネントとスキルを提供するリポジトリ。READMEには、スキルとMCPサーバーを使う方法、ローカルスキル、必要なファイルのコピーという利用経路が記載されている。

## 依存関係

- README記載の推奨手順では、skills CLIでスキルを追加し、Claude CodeまたはGemini CLIからHTTP transportでMCPサーバーに接続する。ローカル利用ではMCPサーバーなしでリポジトリ内のソースを読む方法も案内されている。

## 実行条件

- READMEのバッジにはSwift 5.0+、iOS 18.0+とある。Showcase Appの実行手順はXcodeプロジェクトを開き、シミュレーターまたは端末を選んでビルド・実行するもの。個々のコンポーネントの追加条件はREADMEの記載範囲では一律に特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順: 1) `npx skills add signerlabs/shipswift-skills` を実行。2) Claude Codeでは `claude mcp add --transport http shipswift https://api.shipswift.app/mcp`、Gemini CLIでは `gemini mcp add --transport http shipswift https://api.shipswift.app/mcp` を実行。3) AIに「Add a shimmer loading animation」などと依頼する。MCPを使わない場合は `npx skills add signerlabs/ShipSwift` を実行する方法もREADMEに記載。これらはREADME上の手順で、実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
