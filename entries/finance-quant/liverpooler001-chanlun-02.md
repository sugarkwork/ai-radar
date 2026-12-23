---
name: "chanlun — 缠论结构分析与概念卡"
genre: "finance-quant"
url: "https://github.com/liverpooler001/chanlun-02"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はTypeScript製のlightweight-charts-indicatorsとして紹介しているが、対象READMEはPythonの分析コードとPine v6指標を説明している。 投稿のTypeScript・MIT・1,869指標という説明は対象READMEで確認できない。READMEは缠论分析とPine v6指標を説明している。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "liverpooler001/chanlun-02"
stars: 125
forks: 40
open_issues: 0
size_kb: 11054
language: "Python"
created: "2026-10-04"
updated: "2026-10-09"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2134891223613927725"]
fetched_at: "2026-12-23T22:36:10.435001+00:00"
---

# chanlun — 缠论结构分析与概念卡

## 出来ること

- K線の標準化、分型、筆、線段、中枢、階層の分析と自己検査を行うコードを提供。TradingView用Pine v6指標、チャート描画、概念カード生成も収録するとREADMEは説明している。

## 目的・背景

- 『教你炒股票』の缠论構造をコード化し、相場データの分析と概念カードの作成に用いる。正式な概念定義は docs/spec/ を参照。売買利益や予測精度は確認できない。

## 依存関係

- README記載の依存関係は Pillow、numpy、reportlab。numpyはスクリーンショット抽出、reportlabはbuild_pdf.py用。

## 実行条件

- Python 3のコマンド例を掲載。出力先やフォントはconfig.pyで設定する。画像注釈・抽出には指定スクリーンショットが必要。Pythonの最小バージョンは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で python3 tools/selfcheck.py を実行し、README記載の自己検査を行う。概念カードを生成する場合は python3 cards/build_all.py を実行。PDFは続けて python3 tools/build_pdf.py で生成する。実行確認は未実施。

## 変更履歴

- 2026-12-23: 初回登録
