---
name: "MasterFabric Realtime Telco"
genre: "other"
url: "https://github.com/masterfabric/masterfabric-realtime-telco"
repo: "masterfabric/masterfabric-realtime-telco"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-20"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 48
size_kb: 5092
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・検知結果は著者が示した実行結果で、独立検証は未確認。実用性と再現性も未確認。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:14:52.021555+00:00"
---

# MasterFabric Realtime Telco

## 出来ること

- READMEによると、合成した携帯ネットワークKPIをKafkaに送り、Spark Structured StreamingでIcebergのbronze・silver・gold系データ処理とセル単位の状態付きアラート検知を行う構成。重複排除、遅延データのwatermark処理、アラートのMERGE出力を扱う。検知対象としてoutage、sleeping cell、congestion、interference、slow degradationを挙げている。

## 目的・背景

- セルごと・時間帯ごとに通常状態が異なること、テレメトリが遅延・順不同・重複して届くこと、運用者が説明可能な種類付きアラートを必要とすることを背景に、ラップトップ規模で動かすストリーミング監視ラボとして説明されている。

## 依存関係

- READMEに示された構成要素はKafka、Spark Structured Streaming、Iceberg。検知処理ではapplyInPandasWithStateとpandasのオフライン再生を記載。ライブ測定環境はApple M4 Pro（24 GB）、Docker through Colima（6 vCPU、10 GB）とされている。

## 実行条件

- READMEは「small enough to run on one laptop」と説明し、測定値についてはApple M4 Pro（24 GB）上のDocker through Colima（6 vCPU、10 GB）での実行と記載。READMEで確認できた範囲では、他のOS・ハードウェアでの要件や再現手順の成否は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはQuickstartへの案内があるが、確認できた本文範囲には具体的なコマンドや一連の起動手順が含まれていないため、ここでは記載しない。

## 変更履歴

- 2026-12-26: 初回登録
