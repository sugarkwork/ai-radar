---
name: "mstack"
genre: "coding-agent"
url: "https://github.com/mubeda/mstack"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。Claude・ChatGPTデスクトップアプリでの一部スキルの動作は作者も未テストと記載。"
repo: "mubeda/mstack"
stars: 0
forks: 0
open_issues: 0
size_kb: 5511
language: "JavaScript"
created: "2026-11-09"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/mauroubeda/status/2120852746236780810"]
fetched_at: "2026-12-20T23:39:30.637974+00:00"
---

# mstack

## 出来ること

- READMEによると、Claude Code、Codex CLI、Antigravity向けの30プラグインを収録。仕様策定、テスト先行計画、コードレビュー、根本原因調査、変更の検証などを個別スキルとして利用できる。

## 目的・背景

- ソフトウェア開発の工程を再利用可能なエージェントスキルに整理する。各スキルに共通のSKILL.mdを置き、ホストごとのマニフェストで配布する構成。

## 依存関係

- READMEはClaude CodeとCodex CLIのネイティブマーケットプレイス対応を説明。Antigravityでは各プラグインを個別にインストールする。補助機能にはNode.jsスクリプトを使うものがある。

## 実行条件

- ホストごとに導入方式が異なる。オフライン品質ツールとベンチマークはソースチェックアウトから実行する。追加依存関係は利用するスキルにより異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeまたはCodex CLIではREADME記載のマーケットプレイスを利用する。Antigravityではプラグインごとに agy plugin install をアドレス指定で実行する。導入後、例えば「use mstack for this」でmstack-autoに適切なスキルの選択を依頼する。

## 変更履歴

- 2026-12-20: 初回登録
