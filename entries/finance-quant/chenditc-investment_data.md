---
name: "investment_data"
genre: "finance-quant"
url: "https://github.com/chenditc/investment_data"
flags: ["unverified"]
risk_notes: "Tushare APIの利用権限によって取得できるデータが異なる。READMEでは指数構成銘柄の月次ウェイト補完にindex_weightの権限が必要とされる。料金条件は不明。"
repo: "chenditc/investment_data"
stars: 1618
forks: 198
open_issues: 16
size_kb: 1232
language: "Python"
created: "2022-07-19"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 27
commits_90d: 53
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/linlin454136/status/2133520906953855162"]
fetched_at: "2026-12-25T07:11:16.765139+00:00"
---

# investment_data

## 出来ること

- Dolt上の金融データを取得し、Qlib形式に変換できる。日次更新では株価と指数データを扱い、指数構成銘柄の履歴や価格・調整係数の整合性を検証する。選択した銘柄と期間の株数ベースの出来高も出力できる。

## 目的・背景

- 中国株の定量分析やQlibでのバックテストに向け、金融データの取得、更新、変換を管理するプロジェクト。指数構成銘柄はCSIの公式リストを優先し、同日の公式リストがない場合はTushareの履歴スナップショットを使用する。

## 依存関係

- 元データにはDoltを使用する。READMEではQlib形式への変換にDockerを使用し、日次更新にはTushareトークンが必要とされる。株数ベースの出来高を個別出力する手順では、ローカルDolt SQLサーバーと指定版のQlibが必要となる。

## 実行条件

- 日次更新はAsia/Shanghaiの日付を使用し、当日の終値収集は17時以降に行う。公開用アーカイブには同じリリースのmanifestが必要。単独実行で生成したimage_digestがnullのmanifestは公開用アセットに使用できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから同一タグのqlib_bin.tar.gzとqlib_bin.manifest.jsonを取得する。
2. リポジトリのqlib/validate_archive.pyに両ファイルと--expected-tag、--require-publishableを指定して検証する。
3. ~/.qlib/qlib_data/cn_dataを展開先として、tar -zxvf qlib_bin.tar.gz -C ~/.qlib/qlib_data/cn_data --strip-components=1を実行する。
日次更新を行う場合はTUSHARE環境変数にトークンを設定し、bash daily_update.shを実行する。

## 変更履歴

- 2026-12-25: 初回登録
