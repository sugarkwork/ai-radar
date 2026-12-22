---
name: "Binance Public Data"
genre: "finance-quant"
url: "https://github.com/binance/binance-public-data"
repo: "binance/binance-public-data"
license: "unknown"
archived: false
flags: ["unverified"]
risk_notes: "アーカイブ済みファイルが後日更新される場合がある。利用条件の詳細は公式のTERMS_AND_CONDITIONSを確認すること。 GitHub APIでライセンスを確認できていません。"
stars: 2621
forks: 633
open_issues: 83
size_kb: 6647
language: "Python"
created: "2020-08-24"
updated: "2026-12-21"
commits_30d: 1
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:40:53.390182+00:00"
---

# Binance Public Data

## 出来ること

- BinanceのSpot、USD-M Futures、COIN-M Futuresの公開市場データを日次または月次のファイルとして取得できる。READMEにはaggTrades、klines、tradesのデータ項目と、それぞれのBinance APIエンドポイントが記載されている。全シンボルに対応するとREADMEは説明している。

## 目的・背景

- Binance公開市場データを取得し、分析や調査に利用するためのリポジトリ。投稿ではAIを用いた金融リサーチシステム構築向けのデータ源として紹介されているが、AI機能や分析結果の効果はREADMEで確認できない。

## 依存関係

- READMEにソフトウェア依存関係の指定はない。データサイトからの取得例としてcurlまたはwgetを示し、チェックサム確認例ではLinuxのsha256sum、Macのshasumを使用している。

## 実行条件

- READMEには特定のOSや実行環境の必須条件は記載されていない。Spotデータは2025-01-01以降、タイムスタンプがマイクロ秒単位。データは日次分が翌日、月次分が月初の最初の月曜日に利用可能になると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例として、月次Spot 1時間足のADABKRWデータをcurlで取得する: `curl -s "https://data.binance.vision/data/spot/monthly/klines/ADABKRW/1h/ADABKRW-1h-2020-08.zip" -o ADABKRW-1h-2020-08.zip`。wgetの例もREADMEに掲載されている。ダウンロードしたZIPの整合性は、同じフォルダーにある`.CHECKSUM`ファイルを使い、Linuxでは`sha256sum -c BNBUSDT-1m-2021-01.zip.CHECKSUM`、Macでは`shasum -a 256 -c BNBUSDT-1m-2021-01.zip.CHECKSUM`で確認する。

## 変更履歴

- 2026-12-22: 初回登録
