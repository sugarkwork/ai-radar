---
name: "dsh-purge Community"
genre: "agent-framework"
url: "https://github.com/kingcharleslzy-ai/dsh-purge"
repo: "kingcharleslzy-ai/dsh-purge"
license: "MIT"
stars: 11654
language: "JavaScript"
created: "2026-10-16"
updated: "2026-11-18"
forks: 4563
open_issues: 54
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7969
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/mingzi206/status/2119633784585019447"]
fetched_at: "2026-11-23T01:28:49.395441+00:00"
---

# dsh-purge Community

> 出典の確認日時: 2026-11-23 01:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- DeepSeek Harnessの自ホスト型プラグインとして、ホストの状態やパッチ適用状況の確認、設定・プロンプト・ルール・プリセットの管理、操作前のスナップショット、ロールバックを提供するとREADMEは説明している。`selfcheck`、`status`、`diagnose`、`backup`、`rollback`などのCLIコマンドも記載されている。

## 目的・背景

- READMEでは、学習や個人プロジェクト、実験、保守作業で、確認や中断による操作上の摩擦を減らし、設定変更を確認・ロールバックできるようにすることを目的としている。モデル自体を変更するものではなく、導入や設定の判断は利用者が行うとしている。

## 依存関係

- README記載の条件は、対応するDeepSeek Harness（DSH）環境。Node.js 18以上が必要で、デスクトップ版に同梱のランタイムも利用できるとしている。`node:sqlite`を使うレッドチームツールにはNode.js 22.5以上が必要。

## 実行条件

- READMEでは、検証済みホストとしてDSH Desktop 0.2.2-rc.3など複数のバージョンを列挙し、その他のホストはインストール可能だが未検証としている。CLI手順は、すでにDSH CLIを導入して`web`プロファイルを利用している場合など、環境ごとの前提を指定している。コミュニティインストーラーは事前にスクリプトを読み、まず`dry-run`を実行して対象インスタンスを確認する手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 初回導入はDSH公式画面でプラグイン索引源`https://kingcharleslzy-ai.github.io/dsh-purge/index.json`を追加し、`dsh-purge Community`を選ぶ方法がREADMEに記載されている。公式CLIを使う場合は、すでに導入済みのDSH CLIと`web`プロファイルを前提に、README記載の固定バージョンのリリースURLを`dsh plugin --profile web add`へ渡す。旧版からの移行やバックアップが必要な場合はコミュニティインストーラーの手順を参照する。

## 変更履歴

- 2026-12-05: 初回登録
