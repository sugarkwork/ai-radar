---
name: "Opening Range Probe (ORP)"
genre: "finance-quant"
url: "https://github.com/VincentWangCD1/spx-opening-range-probe"
repo: "VincentWangCD1/spx-opening-range-probe"
license: "MPL-2.0"
stars: 39
language: "unknown"
created: "2026-11-21"
updated: "2026-12-25"
forks: 2
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 13
size_kb: 1686
archived: false
flags: ["unverified"]
risk_notes: "READMEは内蔵アバターの権利が原権利者に属すると記載し、公開配布時の許諾確認を求めている。README記載の履歴統計・照合結果は作者の説明であり、独立検証は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/_zheergen/status/2138957921128194221"]
fetched_at: "2027-01-01T16:07:06.709901+00:00"
---

# Opening Range Probe (ORP)

## 出来ること

- TradingViewで使うPine Script v6指標。開場後30分の高値・安値、突破後の初回リテスト、局所高安値の試し、MACDダイバージェンスを表示する。リアルタイム方向スコアと米東部時間10:30に固定する初動1時間スコアを併記する。READMEには過去60取引日の開場レンジ分位、過去5取引日の高値・安値、アラートとJournal JSON/CSV出力の説明もある。スクリプトは取引を実行しない。

## 目的・背景

- 開場後の価格行動を分析し、突破・リテストや方向スコアなどをチャート上で確認するための指標。READMEは各表示が示す条件と、データ源、取引時間、欠損データが結果に与える制約を説明している。

## 依存関係

- TradingViewとPine Script v6。READMEは配布版をTradingViewの指標入口から追加する方法と、ソースをPineエディタへ貼り付ける方法を記載。

## 実行条件

- READMEが挙げる対応足は標準ローソク足の1、5、15、30、60分。既定の計算時刻はニューヨーク時間、通常取引時間は09:30–16:00。半日取引日はスクリプト内カレンダーに登録された日を13:00終了として扱う。足や対象時間のデータが欠ける場合、一部の出力は空欄になり得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. TradingViewで標準ローソク足の1分足を開く。2. README記載のTradingView公開入口から追加するか、Pineエディタで新規指標を作り、公式リポジトリのORP.pine全体を貼り付けて保存・追加する。3. 各チャートには合一版を1回だけ追加し、署名のバージョンと選択された銘柄プロファイルを確認する。4. 必要な表示設定を有効にし、旧版から移行する場合は既存アラートを再作成する。

## 変更履歴

- 2027-01-01: 初回登録
