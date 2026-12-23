---
name: "Cayu"
genre: "agent-framework"
url: "https://github.com/cayu-dev/cayu"
repo: "cayu-dev/cayu"
license: "Apache-2.0"
stars: 969
language: "Python"
created: "2026-07-16"
updated: "2026-12-22"
forks: 71
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 148590
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135510486389330420"]
fetched_at: "2026-12-23T03:09:43.589709+00:00"
---

# Cayu

## 出来ること

- 公式READMEによると、Cayuは長時間稼働するエージェント向けのPython実行基盤。耐久セッションと復旧、ツール実行前の承認、モデル呼び出しごとの予算上限チェック、タイマーやバックグラウンド処理、複数エージェント連携を提供する。Claude CodeやCodexをアプリケーションのステップとして実行する機能も記載されている。

## 目的・背景

- 作者は、エージェントの本番運用ではモデル・ツールのループに加え、スケジューリング、永続状態、認証情報、実行環境、人の介入、復旧、コスト管理、評価が必要だったとしてCayuを開発したと説明している。これはREADMEに記載された作者側の背景説明。

## 依存関係

- READMEに依存関係の全一覧は記載されていない。外部エージェント連携には `cayu[claude-agent-sdk]` または `cayu[codex]` の追加指定が記載されている。

## 実行条件

- READMEではPython 3.11以降が必要とされている。CayuはPython APIとコンポーネントで構成され、通常のPythonでエージェント、ツール、ワークフローを組み立てる。外部エージェント実行にはLinuxのLandlock ABI 6とseccompを使うランチャー、サンドボックスなしのローカルランチャー、またはDockerランチャーが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、まず `pip install cayu pytest` を実行し、生成されるプロジェクトを使って開始する手順が示されている。モデルを使わない再起動可能なサポートエージェント例は `cayu guide order-support`、例のヘルプは `python -m cayu.examples.order_support --help` で確認できる。

## 変更履歴

- 2026-12-23: 初回登録
