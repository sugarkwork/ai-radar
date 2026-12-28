---
name: "Grok Build ↔ Claude Code Bridge"
genre: "coding-agent"
url: "https://github.com/xai-org/grok-build-plugin-cc"
repo: "xai-org/grok-build-plugin-cc"
license: "Apache-2.0"
stars: 328
language: "JavaScript"
created: "2026-07-10"
updated: "2026-11-07"
forks: 91
open_issues: 68
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 30
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137399263852171519"]
fetched_at: "2026-12-28T16:19:02.930089+00:00"
---

# Grok Build ↔ Claude Code Bridge

## 出来ること

- Grok BuildをClaude Codeに接続し、コードレビュー、設計・リスクの批評、調査や実装の委任、Claudeのトランスクリプト取り込みを行うプラグイン。実行状況の管理、結果表示、停止にも対応する。

## 目的・背景

- Claude Codeの作業からGrok Build CLIを利用するブリッジ。READMEによると、実際のgrok CLIを子プロセスとして起動し、実行状態はプラグイン側でPIDとログファイルにより管理する。

## 依存関係

- Node.js 18.18以上とGrok Build CLI（grok）が必要。CLIはPATH上に置くかGROK_BINARYで指定する。grok modelsが成功するログイン済みセッションも必要。READMEでは実行時コードはNode標準ライブラリのみと説明されている。

## 実行条件

- Claude Codeのプラグイン機能を使い、xai-org/grok-build-plugin-ccをマーケットプレイスとして追加してからgrok-build@xai-grok-buildをインストールする。導入後に/reload-pluginsを実行。準備状態の確認は/grok-build:check。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで次を実行する:

```text
/plugin marketplace add xai-org/grok-build-plugin-cc
/plugin install grok-build@xai-grok-build
/reload-plugins
/grok-build:check
```

レビューは`/grok-build:review --wait`、批評は`/grok-build:critique --wait`、委任は`/grok-build:delegate 調査または実装の依頼`で起動できる。READMEにはreviewのCLI実行例として`--permission-mode plan`と`--sandbox read-only`が示され、書き込み可能な実行は`--write`を渡す場合と説明されている。

## 変更履歴

- 2026-12-28: 初回登録
