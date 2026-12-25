---
name: "BullMQ"
genre: "other"
url: "https://github.com/taskforcesh/bullmq"
flags: ["unverified"]
risk_notes: "READMEの「fastest」「most reliable」は作者の主張であり、比較条件や実測結果は添付範囲では確認できない。実行に必要なRedisの対応バージョンも不明。"
repo: "taskforcesh/bullmq"
stars: 9701
forks: 826
open_issues: 533
size_kb: 456156
language: "TypeScript"
created: "2018-12-19"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 94
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136169284992970858"]
fetched_at: "2026-12-25T05:18:26.502467+00:00"
---

# BullMQ

## 出来ること

- Queueでジョブを投入し、Workerで処理する。QueueEventsで完了・失敗を監視できる。FlowProducerで親子関係を持つジョブを追加する例もある。

## 目的・背景

- Redisをバックエンドとする分散ジョブキュー。READMEではNode.js/Bunを本リポジトリの対象とし、Python、Rust、Elixir、.NET、Go、PHPの実装も案内している。

## 依存関係

- Redisを使用する。node-redisアダプター利用時はredis v5以上、Valkey Glideアダプター利用時は@valkey/valkey-glideの追加インストールを案内している。

## 実行条件

- Node.js/Bun向けの導入例がある。OSおよびNode.jsの最低バージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では yarn add bullmq で導入する。Queue('Paint')を作成してqueue.addでジョブを投入し、同名のWorkerで処理する。必要に応じてQueueEventsのcompleted・failedイベントを購読する。

## 変更履歴

- 2026-12-25: 初回登録
