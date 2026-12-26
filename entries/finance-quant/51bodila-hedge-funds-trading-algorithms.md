---
name: "hedge-funds-trading-algorithms"
genre: "finance-quant"
url: "https://github.com/51bodila/hedge-funds-trading-algorithms"
repo: "51bodila/hedge-funds-trading-algorithms"
license: "unknown"
stars: 60
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 38
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 4083
archived: false
flags: ["unverified"]
risk_notes: "READMEでは暗号資産60銘柄（2023年1月〜2026年11月、取引ごと0.10%）と米国株505銘柄（2014年3月〜2018年2月、取引ごと0.05%）の検証を記載し、123アルゴリズム中10件が手数料後に利益、両市場で利益となったものが2件と報告している。これは作者による報告で、独立実測ではない。README抜粋では残りの検証条件や結果の限界を確認できないため、成績の一般化は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136855990595449092"]
fetched_at: "2026-12-26T19:18:33.988828+00:00"
---

# hedge-funds-trading-algorithms

## 出来ること

- READMEによると、101件の数式、151件の戦略カード、計252件を収録し、うち181件にコードがある。内訳は数式101件、オプション戦略58件、価格ルール22件。暗号資産・米国株の価格を取得して123件をテストし、選択期間と評価期間を分け、手数料を差し引く機能を説明している。

## 目的・背景

- READMEは、取引アイデアの検討で手数料や損失年を考慮し、将来情報を使わずに評価する用途を掲げている。

## 依存関係

- READMEにはPython 3.10以上と記載。Windows手順ではPythonとpipを使用し、macOS/Linux手順ではインストールスクリプトを実行する。追加の依存関係の全容は提示されたREADME範囲から確認できない。

## 実行条件

- README記載の実行環境はPython 3.10以上。Windowsではリポジトリをcloneして `python -m pip install -e ".[stocks]"`、続けて `python algo.py`。macOS/LinuxではREADME記載のインストールスクリプトを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではREADME記載のコマンドでclone、`.[stocks]` extrasをインストールし、`python algo.py`を実行する。CLI例として `algo best --crypto`、`algo best --stocks`、`algo test` が示されている。READMEは暗号資産と米国株の価格取得元としてBinanceまたはYahooを挙げる。

## 変更履歴

- 2026-12-26: 初回登録
