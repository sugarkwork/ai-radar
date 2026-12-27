---
name: "form4 — SEC Insider Trading Tracker"
genre: "finance-quant"
url: "https://github.com/fnneves/insider-sec-forms"
repo: "fnneves/insider-sec-forms"
license: "unknown"
stars: 8
language: "Python"
created: "2026-06-01"
updated: "2026-06-01"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 224
archived: false
flags: ["unverified"]
risk_notes: "READMEおよび提供されたリポジトリ情報ではライセンスを確認できない。実機での動作、データの正確性、投資判断への有効性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:41:02.381310+00:00"
---

# form4 — SEC Insider Trading Tracker

## 出来ること

- 米国上場銘柄のSEC Form 4を取得し、買付・売却・オプション行使・取引後保有数を色分けした表と集計としてターミナルに表示する。READMEによると、通常の無償付与や源泉徴収行は既定で非表示にし、分割された取引ロットを加重平均価格でまとめ、重複するオプション行使行を除く。これらはREADME記載の機能で、独立した動作確認はしていない。

## 目的・背景

- SEC Form 4に記載されたインサイダー取引を銘柄別に確認するための小規模なPython CLI。READMEはSEC EDGAR APIからデータを取得すると説明している。

## 依存関係

- Python 3.10以上。README記載のrequirements.txt依存パッケージはhttpx、pandas、rich。SECへのリクエストには連絡先を含むUser-Agentの設定が必要。

## 実行条件

- README記載の手順では仮想環境を作成してrequirements.txtから依存関係を導入し、SEC_USER_AGENT環境変数または.envファイルを設定する。利用例はpython tracker.py TICKER、--limitで表示件数を指定、--allで通常非表示のA・Fコードの行を含める方法。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、仮想環境を作成して有効化し、pip install -r requirements.txtを実行する。SEC_USER_AGENTに連絡先を設定した後、python tracker.py NVDA --limit 50のように実行する。

## 変更履歴

- 2026-12-27: 初回登録
