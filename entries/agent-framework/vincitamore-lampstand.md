---
name: "lampstand"
genre: "agent-framework"
url: "https://github.com/vincitamore/lampstand"
repo: "vincitamore/lampstand"
license: "MIT"
stars: 11
language: "JavaScript"
created: "2026-11-03"
updated: "2026-11-07"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1585
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123265032553124275"]
fetched_at: "2026-12-24T18:28:43.131148+00:00"
---

# lampstand

## 出来ること

- Hermes AgentとOMPにプラグインとして導入でき、CLIも提供する。作業原則、ルール、タスク、決定、知識などをGitリポジトリ内で共有し、各チャットの開始時にhouseの内容から短いkernelを読み込む。共有ルームを介したチャット間の連携、Hermesのメッセージアプリ経由のルームrelay、サブエージェント向けのコンテキスト投影、保守ゲート、スケジューラ機能もREADMEに記載されている。

## 目的・背景

- 作者は、複数のチャットや作業者が同じ原則と記録に基づいて働けるようにする仕組みとして説明している。ルールは利用者が採用するまで有効にならず、変更はGit commitとして確認できるとREADMEに記載されている。

## 依存関係

- READMEではNode.js 22.13以降またはBun、およびGitが必要とされている。共有ルーム連携にはagoraの導入が必要。並列作業はHermesの委任機能、OMP subagents、background jobsなどホスト側の機能を使う。

## 実行条件

- Hermes AgentまたはOMPのプラグインとして利用できる。README記載のインストール例は、Hermesでは `hermes plugins install vincitamore/lampstand`、OMPでは `omp plugin install "github:vincitamore/lampstand#v0.3.0"`。houseの作成は `lampstand init ~/my-house`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.13以降またはBunとGitを用意し、利用するホストにプラグインを導入する。次に `lampstand init ~/my-house` を実行してhouseの場所、名前、目的、ルールの作り方などを設定する。作成したフォルダを作業フォルダとしてチャットを開始する。

## 変更履歴

- 2026-12-24: 初回登録
