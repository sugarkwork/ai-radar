---
name: "QuestDB"
genre: "finance-quant"
url: "https://github.com/questdb/questdb"
flags: ["unverified"]
risk_notes: "性能値は作者側のベンチマーク報告。独立検証は未確認。Enterpriseの自動階層化はOSS版の機能に含めない。"
repo: "questdb/questdb"
stars: 17610
forks: 1728
open_issues: 1699
size_kb: 2318919
language: "Java"
created: "2014-04-28"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135603809040969994"]
fetched_at: "2026-12-23T11:12:48.145084+00:00"
---

# QuestDB

## 出来ること

- 取引・気配値などの時系列データを取り込み、SQLで集計・照合できる。SAMPLE BYでOHLCVを集計し、ASOF JOINで取引に直近の気配値を結合する例がある。

## 目的・背景

- 順不同のイベント、重複排除、継続的な取り込みと履歴分析を扱うための時系列DB。戦略研究の市場データ基盤として利用できる。売買執行エンジンとしての機能はREADMEでは確認できない。

## 依存関係

- Dockerで起動可能。Apple SiliconのmacOSではHomebrewも利用可能。READMEによればデータ処理経路にサードパーティ依存はない。

## 実行条件

- Docker例ではポート9000と8812を公開する。HomebrewのネイティブライブラリはApple Silicon向けで、Intel MacではDockerを使用する。OSS版のParquet変換はALTER TABLEで手動実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `docker run -p 9000:9000 -p 8812:8812 questdb/questdb` で起動する。READMEのSQL例は公開デモでも試せる。EURUSDの15分足はfx_tradesをSAMPLE BY 15mで集計する。

## 変更履歴

- 2026-12-23: 初回登録
