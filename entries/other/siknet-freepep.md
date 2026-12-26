---
name: "FreePEP"
genre: "other"
url: "https://github.com/siknet/FreePEP"
repo: "siknet/FreePEP"
license: "MIT"
stars: 1988
language: "Python"
created: "2026-08-31"
updated: "2026-12-21"
forks: 294
open_issues: 3
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 257
archived: false
flags: ["unverified"]
risk_notes: "READMEでは教材の著作権は人民教育出版社等に帰属するとし、商用利用を禁止、ダウンロード後24時間以内の削除を求めています。利用時はこの条件と公式教材の利用条件を確認してください。README内の大量取得を促す説明と、他利用者への負荷を抑えるよう求める注意書きは併記されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2132994112865566836"]
fetched_at: "2026-12-26T06:49:07.498618+00:00"
---

# FreePEP

## 出来ること

- 人教社中小学電子教材プラットフォーム向けに、教材カタログから学段・学科・学年などを選び、一括ダウンロードしてPDFに合成するツール。READMEは780冊超の内蔵カタログ、WebUIと対話式CLI、高解像度JPG取得とPDF合成を説明しています。これらはREADME記載の機能説明で、独立した動作検証はしていません。

## 目的・背景

- 教材を個別に探して保存・結合する作業をまとめて行う目的で、人民教育出版社の中小学電子教材プラットフォームに対応するとREADMEに記載されています。教材データの著作権は人民教育出版社および関連権利者にあると明記されています。

## 依存関係

- READMEのソース実行手順では `requirements.txt` のPython依存関係をインストールし、Playwright用Chromiumを `playwright install chromium` で導入します。PDF生成にはPillowを使用すると記載されています。

## 実行条件

- Windows向けにはFreePEP.exeの配布パッケージを実行する方法がREADMEに記載されています。ソースから実行する場合はPython環境が必要で、WebUIは `python webui.py`、CLIは `python cli.py` で起動します。READMEはmacOSのソース実行時にもPlaywright Chromiumの導入が必要と説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから使う場合、リポジトリを取得し、`pip install -r requirements.txt` と `playwright install chromium` を実行します。WebUIは `python webui.py`、CLIは `python cli.py` で起動します。CLIでは `--xd`、`--xk`、`--nj` などで対象を絞ってダウンロードできます。READMEは `-y` による確認省略も案内しています。

## 変更履歴

- 2026-12-26: 初回登録
