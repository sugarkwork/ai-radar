---
name: "Indicator Go v2"
genre: "finance-quant"
url: "https://github.com/cinar/indicator"
repo: "cinar/indicator"
license: "AGPL-3.0"
stars: 1960
language: "Go"
created: "2021-06-11"
updated: "2026-12-26"
forks: 298
open_issues: 63
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 9
size_kb: 2752
archived: false
flags: ["unverified"]
risk_notes: "バックテストは実取引の実績ではなく、流動性・約定遅延・市場インパクト・手数料・スリッページ等を反映しない場合があるとREADMEが説明している。戦略の収益性や実運用での成果は確認されていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130635572230140169"]
fetched_at: "2026-12-28T12:58:29.159593+00:00"
---

# Indicator Go v2

## 出来ること

- Go向けのテクニカル分析指標、戦略、バックテストのフレームワークを提供する。READMEにはMACD、KDJを含む80種類以上の指標が掲載され、指標・戦略は設定可能と説明されている。Go channelによるデータストリーム入出力に対応し、sliceとの変換ヘルパーも案内されている。

## 目的・背景

- READMEは、教育・研究・情報提供を目的とするライブラリと明記している。バックテスト結果は実取引を表さず、流動性や約定遅延、手数料、スリッページ等の影響を十分に反映しない可能性があるとしている。投資・取引助言ではなく、利益や損失回避を保証しない。

## 依存関係

- READMEに依存パッケージの一覧は確認できない。

## 実行条件

- Go moduleとして提供され、Go genericsを利用するとREADMEに記載されている。必要なGoのバージョンやOS条件は、提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはGo Referenceへのリンクと、sliceをchannelへ変換する`helper.SliceToChan`、channelをsliceへ変換する`helper.ChanToSlice`を案内している。具体的な導入・実行コマンドは、提供されたREADME本文では確認できない。

## 変更履歴

- 2026-12-28: 初回登録
