---
name: "Dapr"
genre: "agent-framework"
url: "https://github.com/dapr/dapr"
repo: "dapr/dapr"
license: "Apache-2.0"
stars: 26270
language: "Go"
created: "2019-06-19"
updated: "2026-12-23"
forks: 2204
open_issues: 526
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 219959
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136819507733598261"]
fetched_at: "2026-12-26T14:23:34.554239+00:00"
---

# Dapr

## 出来ること

- Daprは分散アプリケーション、ワークフロー、AIエージェント向けのランタイム。公式READMEによると、ワークフローの進行状況を永続化し、プロセスのクラッシュやPod・ノードの再起動後に未完了の次のステップから再開する。ワークフローパターン、耐久タイマー、再試行ポリシー、子ワークフロー、実行中インスタンスのバージョニングや管理機能も記載されている。

## 目的・背景

- 長時間実行するワークフローやAIエージェントが、障害やインフラの中断で進行状況を失わずに動作するためのランタイムとして紹介されている。

## 依存関係

- READMEには、Daprはsidecarとして動作し、HTTPとgRPCを通じて各言語から機能を利用できるとある。個別の導入依存関係はここに添付されたREADME本文では確認できない。

## 実行条件

- READMEではKubernetes、クラウド、エッジ、ローカルで実行できると説明されている。具体的なバージョン要件や導入手順の詳細は添付README本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはワークフロー概要、パターン、クイックスタートへのリンクを案内している。具体的なセットアップ手順は添付されたREADME本文には含まれていない。

## 変更履歴

- 2026-12-26: 初回登録
