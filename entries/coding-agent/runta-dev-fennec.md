---
name: "Fennec"
genre: "coding-agent"
url: "https://github.com/runta-dev/fennec"
repo: "runta-dev/fennec"
stars: 40
forks: 5
open_issues: 2
size_kb: 91327
language: "Go"
created: "2026-11-06"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/milesfroqx/status/2131803648292471000"]
fetched_at: "2026-12-27T09:33:35.985001+00:00"
---

# Fennec

## 出来ること

- Codex、Claude Code、Antigravityなどのエージェントセッションをクラウドコンピューターで継続実行し、`fen` CLIから同じセッションへ再接続できます。iPhoneアプリからセッションの確認や応答もできるとREADMEは説明しています。

## 目的・背景

- ノートPCを閉じたり、Wi-Fiが切れたり、ターミナルを終了したりしても、エージェントの作業を継続させる用途として紹介されています。Runta Cloudまたは自分のLinuxサーバーを使う構成が案内されています。

## 依存関係

- READMEは対応エージェントとしてCodex、Claude Code、Antigravity CLI、Pi、Cursor CLI、Grok Build、OpenCode、ZCode、Kimi Codeを掲載しています。個別エージェントの導入要件や全依存関係は、添付READMEの範囲では確認できません。

## 実行条件

- READMEによると、macOSアプリはApple Silicon向け、`fen` CLIはLinuxとmacOS向けです。iPhoneからの操作にはApp Store版アプリが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSではFennecをダウンロードして起動し、Runtaにサインインするか自前サーバーを使う設定にして、AgentsでエージェントをCloud computerに設定します。CLIはREADME記載の `curl -fsSL https://runfennec.com/install.sh | sh` で導入後、`fen login` を実行します。

## 変更履歴

- 2026-12-27: 初回登録
