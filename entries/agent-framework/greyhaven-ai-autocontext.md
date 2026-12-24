---
name: "AutoContext"
genre: "agent-framework"
url: "https://github.com/greyhaven-ai/autocontext"
repo: "greyhaven-ai/autocontext"
license: "Apache-2.0"
stars: 1356
language: "Python"
created: "2026-02-11"
updated: "2026-12-23"
forks: 114
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 36021
archived: false
flags: ["unverified"]
risk_notes: "README記載のQwen重み空間再現はlive reproductionがpendingで、GPU実行も未完了です。CPU実験についても、READMEは構成されたタスクによる結果がベンチマーク向上を立証するものではないと記載しています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135994106551656509"]
fetched_at: "2026-12-24T08:47:13.161935+00:00"
---

# AutoContext

## 出来ること

- エージェントに目標を与え、評価を伴うタスク実行を行い、有用な学びを次回に残すハーネスです。READMEによると、実行の記録、レポート、プレイブック、データセット、任意のローカルモデル学習用成果物を生成します。

## 目的・背景

- エージェントのタスク実行から有用な知見を保持し、行き詰まった試行を捨てて、後続の実行やエージェントの反復に活用することを目的としています。

## 依存関係

- READMEにはPython CLI・ライブラリ向けのuvコマンド、TypeScript/Node CLI向けのbunコマンドが記載されています。npm CLIとTUIはNode.js 22.19.0以上が必要とされています。

## 実行条件

- README記載の導入例はPython版がuv、TypeScript/Node版がbunを使用します。npm CLIとTUIの実行にはNode.js 22.19.0以上が必要です。Qwen関連のGPU実行はREADME上で未完了です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入コマンド例：Python CLIは `uv tool install autocontext==0.19.1`、Pythonライブラリは `uv pip install autocontext==0.19.1`、TypeScript/Node CLIは `bun add -g autoctx@0.19.1`、Pi拡張は `pi install npm:pi-autocontext@0.12.0`。

## 変更履歴

- 2026-12-24: 初回登録
