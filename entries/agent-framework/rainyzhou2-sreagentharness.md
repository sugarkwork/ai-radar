---
name: "SreAgentHarness"
genre: "agent-framework"
url: "https://github.com/rainyZhou2/SreAgentHarness"
repo: "rainyZhou2/SreAgentHarness"
license: "Apache-2.0"
stars: 286
language: "Go"
created: "2026-11-06"
updated: "2026-12-26"
forks: 16
open_issues: 1
commits_30d: 90
commit_cadence: "daily"
commits_90d: 100
size_kb: 11744
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるClaude・Gemini対応はREADMEで確認できず、モデルプロバイダーの対応範囲は不明。READMEのWorkBench結果はシミュレーター上のエージェント動作評価であり、本番環境のレイテンシ測定ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2123780660800151614"]
fetched_at: "2026-12-26T02:18:31.641330+00:00"
---

# SreAgentHarness

## 出来ること

- アラート調査、変更の承認・実行、サービス指標による復旧確認を扱うSREエージェントランタイム。Workが復旧目標を複数回のRunや再起動をまたいで追跡する。承認は提案された変更に結び付けられ、古い承認で別の操作を許可しない設計と説明されている。

## 目的・背景

- インシデント対応の調査・変更・復旧判定を追跡し、復旧目標に対する証拠や操作をレビューするためのプロジェクト。READMEのデモはシミュレーション環境であり、本番の性能を示すものではない。

## 依存関係

- クイックスタートのシミュレーションにはGo 1.26.12、Bash、Python 3、curl、shasumが必要。デモは一時SQLiteストレージとシミュレートしたメトリクスを使い、モデルキーとKubernetesクラスターは不要。チームサーバーではPostgreSQL 14+を利用し、API・worker・schedulerを分離する場合はNATS JetStreamが必要とREADMEに記載。

## 実行条件

- リポジトリルートで `BASE_URL= scripts/work/demo.sh` を実行すると、シミュレーション付きクイックスタートを開始できる。デスクトップはWails v2とSQLiteランタイムを含む構成、ローカルCLIはSQLite、チームサーバーはPostgreSQLを使うとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の前提ツールを用意し、リポジトリルートで `BASE_URL= scripts/work/demo.sh` を実行する。デモでは不一致のアクションハッシュを拒否し、正しい承認後に実行、設定されたエラー率条件を30秒間満たした場合にWorkがSUCCEEDEDになる。これはローカルシミュレーターの手順と結果で、実環境での動作確認を示すものではない。

## 変更履歴

- 2026-12-26: 初回登録
