---
name: "大麦抢票自动化系统"
genre: "other"
url: "https://github.com/WECENG/ticket-purchase"
repo: "WECENG/ticket-purchase"
license: "unknown"
stars: 8557
language: "Python"
created: "2023-10-12"
updated: "2026-05-14"
forks: 1038
open_issues: 60
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1232
archived: false
flags: ["unverified"]
risk_notes: "READMEは学習・研究用途のみ、商用利用不可と記載。README末尾の最終更新表記は2024年10月だが、リポジトリの最終pushは2026-05-14。実際の動作や成功率は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/momoai_daily/status/2123697889591627928"]
fetched_at: "2026-12-25T18:32:32.140483+00:00"
---

# 大麦抢票自动化系统

## 出来ること

- READMEはSeleniumを使うWeb操作とAppiumを使うAndroid操作に対応すると説明。都市、日付、価格、観覧者などを設定し、自動選択と再試行を行う機能を掲げている。成功率向上などの効果は作者の説明であり、独立検証されていない。

## 目的・背景

- 大麦網でのチケット購入操作をWebまたはAndroid端末から自動化するツール。READMEは学習・研究用途とし、商用利用を不可としている。

## 依存関係

- Python 3.9以上。Web版はChromeとChromeDriver（自動ダウンロード）。Android版はNode.js 20.19.0以上、22.12.0以上または24.0.0以上、Appium 3.1.0以上、UiAutomator2ドライバー、Android SDKが必要。Python依存関係はPoetryまたはrequirements.txtから導入する手順。

## 実行条件

- README記載の対応OSはmacOS、Windows、Linux。Web版はChromeが必要。Android版はAndroid SDK環境変数を設定し、実機またはエミュレーター、大麦アプリ、Appiumサーバーを用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してPython依存関係を導入し、各版の設定ファイルに公演URLや検索語、観覧者、都市、日付、価格を設定する。Web版はdamaiディレクトリでpython damai.pyを実行。Android版はAppiumサーバーと端末を準備し、damai_appiumディレクトリでdamai_app_v2.pyを実行する。READMEには注文を自動送信する設定項目if_commit_orderも記載されている。

## 変更履歴

- 2026-12-25: 初回登録
