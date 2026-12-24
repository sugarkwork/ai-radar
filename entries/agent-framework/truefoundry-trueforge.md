---
name: "TrueForge"
genre: "agent-framework"
url: "https://github.com/truefoundry/trueforge"
repo: "truefoundry/trueforge"
flags: ["unverified"]
risk_notes: "READMEはローカルモードを本番・インターネット公開向けではないとし、localhostでの利用を案内しています。機能の説明はREADMEに記載された作者側の説明であり、独立した実機検証ではありません。"
stars: 7365
forks: 634
open_issues: 198
size_kb: 80463
language: "TypeScript"
created: "2026-07-23"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xGky/status/2133774505348870405"]
fetched_at: "2026-12-24T12:00:52.070758+00:00"
---

# TrueForge

## 出来ること

- 公式READMEによると、モデル呼び出し、MCPツール、skills、サンドボックス実行、承認、コンテキスト管理、セッション状態を扱うエージェント実行環境です。チャットUI、HTTP APIとTypeScript SDK、埋め込み用UI SDKを提供すると説明されています。サンドボックスは必要時にプロビジョニングされ、READMEではDaytonaを利用するとしています。

## 目的・背景

- READMEは、ストリーミング、セッション保存、ツールサーバー、サンドボックス、承認、UIなど、エージェントを運用するための要素をまとめて提供する目的を掲げています。

## 依存関係

- README記載では、ローカルモードはSQLiteを使い、追加インフラは不要です。ホストモードはPostgresとRedisを使い、Docker Compose、Helm、またはRailwayでの実行方法が案内されています。サンドボックスはDaytonaを利用すると記載されています。

## 実行条件

- READMEのバッジにはNode.js >= 24とあります。ローカルモードは1プロセスで動作し、READMEは個人利用・試用向けとして説明しています。共有環境や本番デプロイにはホストモードを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のクイックスタートは `npx @truefoundry/trueforge@latest` の実行です。モデル、ツール、skillsを接続し、再利用可能なエージェントを作成する手順は公式Quickstartに案内されています。

## 変更履歴

- 2026-12-24: 初回登録
