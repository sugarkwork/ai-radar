---
name: "カシオの関数電卓上で動作する超小型ツンデレAI「USTM-1」の構成と実行方法"
genre: "article"
url: "https://gigazine.net/news/20261225-ustm-1-casio-calculator-tsundere-ai/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "モデル容量・RAM使用量・生成速度は記事と作者READMEに記載された作者側の説明で、独立実測ではない。記事の98.25 KiBはモデルとトークナイザーの合計であり、README記載の配布済み電卓アプリ本体は146.11 KiB。READMEは用途を英語の雑談に絞った実験モデルとし、事実回答・計算・コーディング用ではないと説明している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/junya108/status/2136945211083530697"]
fetched_at: "2026-12-27T01:24:18.550616+00:00"
---

# カシオの関数電卓上で動作する超小型ツンデレAI「USTM-1」の構成と実行方法

## テーマ

- 155,472パラメーターの英語会話モデルUSTM-1について、Casio fx-9750GIII上で動かす構成と、PCで試す手順を紹介する記事。

## 著者の主張

- 記事はUSTM-1について、モデルとトークナイザーの合計容量が98.25 KiB、必要RAMが約67.8 KiB、電卓上で毎秒約1トークンを生成すると説明する。作者READMEには、PCでリポジトリを取得してrequirements.txtを導入し、chat.pyを実行する手順がある。fx-9750GIIIではUSB Flashモードでcalculator/TSUNCHAT.g1aをドライブ直下へコピーし、メニューから起動する手順と、fxsdk・gint 2.11以降・sh-elf-gccを使ったビルド手順が掲載されている。

## 裏取り・注意点

- 作者本人のREADMEも、USTM-1を英語の雑談に絞った小規模な実験モデルと説明し、事実回答・計算・コーディング用ではないとしている。性能値は作者側の記載として扱う。README記載の配布済み電卓アプリ本体は146.11 KiBで、記事の98.25 KiB（モデルとトークナイザーの合計）とは対象が異なる。手順や性能の独立した再現確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GIGAZINE記事（公開日・記事の説明）: https://gigazine.net/news/20261225-ustm-1-casio-calculator-tsundere-ai/
作者本人のGitHub README（構成・用途・実行手順）: https://github.com/Mingaycat/USTM-1

## 変更履歴

- 2026-12-27: 初回登録
