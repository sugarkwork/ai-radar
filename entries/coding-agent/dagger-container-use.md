---
name: "container-use"
genre: "coding-agent"
url: "https://github.com/dagger/container-use"
flags: ["unverified"]
risk_notes: "READMEはプロジェクトを実験段階と説明しています。記載された機能・効果はREADME上の説明であり、独立した実機検証ではありません。"
repo: "dagger/container-use"
stars: 4102
forks: 214
open_issues: 64
size_kb: 3287
language: "Go"
created: "2025-05-23"
updated: "2026-11-14"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/h0russs/status/2119458812641886281"]
fetched_at: "2026-11-22T13:37:22.745574+00:00"
---

# container-use

> 出典の確認日時: 2026-11-22 13:36 UTC ～ 2026-11-22 13:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- MCP対応のコーディングエージェント向けCLI/MCPサーバーです。エージェントごとに独立したコンテナ環境とGitブランチを使い、複数エージェントの作業を分ける機能、コマンド履歴・ログの確認、エージェント環境への介入、Gitでの成果確認をREADMEで説明しています。

## 目的・背景

- コーディングエージェントを並行して動かし、互いの作業に干渉しにくい開発環境を用意することを目的としています。プロジェクトは初期開発中で、READMEではexperimentalとされています。

## 依存関係

- READMEではDaggerを基盤としており、利用にはMCP対応エージェントが必要と説明しています。

## 実行条件

- READMEにはmacOS向けのHomebrewインストール例と、全プラットフォーム向けのインストールスクリプト例があります。エージェント側ではMCPサーバーとして `container-use stdio` を設定します。個別環境での動作条件はREADMEの記載だけでは確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例ではmacOSは `brew install dagger/tap/container-use` でインストールします。Claude Codeの場合は対象リポジトリで `claude mcp add container-use -- container-use stdio` を実行してMCPサーバーを登録します。全エージェント向けのセットアップガイドも案内されています。

## 変更履歴

- 2026-12-05: 初回登録
