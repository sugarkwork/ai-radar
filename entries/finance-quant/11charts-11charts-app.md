---
name: "11Charts"
genre: "finance-quant"
url: "https://github.com/11charts/11charts-app"
repo: "11charts/11charts-app"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEからライセンス条件を確認できませんでした。利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
stars: 1014
forks: 292
open_issues: 0
size_kb: 559
language: "unknown"
created: "2026-12-12"
updated: "2026-12-20"
archived: false
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RoundtableSpace/status/2134578302220390709"]
fetched_at: "2026-12-21T03:44:50.993274+00:00"
---

# 11Charts

## 出来ること

- 公式READMEは、Footprint、delta clusters、CVD、volume profile、TPO、DOM ladder、big trades、liquidationsを挙げています。また、チャートを開いている間に受信したtickをディスクへ記録し、tick replayで再生できると説明しています。paper tradingとBybitでのlive tradingも記載されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- READMEによると、開発チームは同種ソフトの月額料金を払っており、費用に見合わないと考えて自作し、無料で提供しています。

## 依存関係

- READMEではJavaは同梱され、ほかにインストールするものはないと説明されています。利用には無料の11Chartsアカウントへのサインインが必要です。

## 実行条件

- README記載の対応環境はWindows 10/11（64-bit）とmacOS 13以降（Apple Silicon）です。Intel Mac版はありません。RAM 8 GBと、利用に伴い増えるtick archive用の数GB以上のディスク容量が必要とされています。配布ビルドは署名されておらず、WindowsではSmartScreenやウイルス対策ソフト、macOSでは初回起動時に警告・ブロックが起きる場合があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、11charts.xyz/downloadまたはGitHub Releasesから対象OS用の配布物を入手して起動し、無料アカウントでサインインします。起動後は既定のワークスペースとBTCUSD perpetualチャートが開き、ローソク足が自動で始まると説明されています。チャートを右クリックするとcluster typeとCluster Settingsがあり、`+` / `-`で価格行をまとめる粒度を変更できます。

## 変更履歴

- 2026-12-21: 初回登録
