---
name: "AgentCarry"
genre: "eval"
url: "https://github.com/cheah505-cyber/AgentCarry"
repo: "cheah505-cyber/AgentCarry"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-12-08"
updated: "2027-01-02"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4468
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/twryunosuke/status/2138838321761841282"]
fetched_at: "2027-01-02T03:01:45.888078+00:00"
---

# AgentCarry

## 出来ること

- READMEによると、ローカルCLI `ac` と7ツールのMCPサーバーを提供し、Git clone・worktree・branchごとにスコープを分けてSQLiteに状態を保存する。人が承認した受け入れ基準を固定し、保護対象のテストや設定の未承認変更、検証後のコード変更、古い検証結果によるタスク完了を検出する機能を掲げている。タスクや作業状況のエージェント間引き継ぎにも対応すると説明されている。これらはREADMEの説明であり、独立した動作検証ではない。

## 目的・背景

- テストが通りGitの作業ツリーがcleanでも、テスト自体が弱められている場合や検証後にコードが変わった場合に、完了扱いを防ぐことを目的としている。READMEには、承認済みの基準を設定した小さなGitリポジトリで、テストを弱めてコミットした状態を検出するデモが掲載されている。

## 依存関係

- READMEにはNode.js 24以上、Git 2.31以上、npmが必要と記載されている。

## 実行条件

- README記載の60秒デモは対話型ターミナルで実行し、`ac init --local-only` 後に受け入れコマンドと保護するテストファイルを指定して `ac task add` を実行する。人による承認として `APPROVE` の入力が必要。グローバルインストールを行わない場合は `ac` を `npx @agentcarry/cli` に置き換える手順も示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデモ手順では、Gitリポジトリを用意して `ac init --local-only`、`ac task add "Fix >=100 discount" --id T1 --acceptance "npm test" --human-approved-policy`、`ac task claim T1` を実行する。その後、保護対象テストを弱めてコミットし、`npm test` が通る状態でも `ac verify T1` が拒否することを確認する。テストを元に戻して実装の境界条件を修正し、再コミットした後に `ac verify T1 && ac task done T1` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
