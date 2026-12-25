---
name: "Ashare"
genre: "finance-quant"
url: "https://github.com/mpquant/Ashare"
flags: ["unverified"]
risk_notes: "新浪・腾讯のデータ切替は作者の説明。現在の接続可否、データの正確性、実取引への適合性は未確認。対応OS、依存パッケージの全体、ライセンス条件は添付READMEから確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "mpquant/Ashare"
stars: 3977
forks: 674
open_issues: 16
size_kb: 187
language: "Python"
created: "2021-06-11"
updated: "2025-12-24"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/linlin454136/status/2133520906953855162"]
fetched_at: "2026-12-25T07:11:03.911405+00:00"
---

# Ashare

## 出来ること

- 中国A株の株価を get_price() で取得し、DataFrame として扱う。READMEには日足・週足・月足および1分、5分、15分、30分、60分足の説明がある。証券コードは sh000001 や 000001.XSHG などの形式を例示している。

## 目的・背景

- 量的研究や株価分析向けのデータ取得処理を簡潔に扱うためのライブラリ。作者は新浪财经と腾讯股票をデータ源とし、障害時に自動切替すると説明している。実注文機能はREADMEに示されていない。

## 依存関係

- READMEは pandas による処理を案内している。作図例では別リポジトリの MyTT と matplotlib を使用する。必須パッケージの完全な一覧はREADMEに記載されていない。

## 実行条件

- 作者は Ashare.py 単体を利用できると説明している。Python から import して使用する。Python の対応バージョンとOSはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Ashare.py を Python の import 対象に置き、READMEの例に従って実行する。
```python
from Ashare import *
df = get_price('sh000001', frequency='1d', count=5)
print(df)
```
履歴の終了日を指定する場合は `get_price('000001.XSHG', frequency='1d', count=5, end_date='2021-04-30')` を使う。

## 変更履歴

- 2026-12-25: 初回登録
