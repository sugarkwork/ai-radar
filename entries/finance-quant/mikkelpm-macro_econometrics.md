---
name: "Econometric Methods for Macroeconomics"
genre: "finance-quant"
url: "https://github.com/mikkelpm/macro_econometrics"
repo: "mikkelpm/macro_econometrics"
license: "MIT"
stars: 167
language: "Jupyter Notebook"
created: "2026-10-29"
updated: "2026-10-30"
forks: 33
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 15912
archived: false
flags: ["unverified"]
risk_notes: "READMEにはノートブック実行時の結果や再現性の独立検証は記載されていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134198551852851402"]
fetched_at: "2026-12-22T10:43:01.897139+00:00"
---

# Econometric Methods for Macroeconomics

## 出来ること

- 定常・非定常時系列の予測、ベクトル自己回帰、弱依存データの推論、動学的因果効果、ベイズ推定、状態空間モデルを講義スライドとPythonのJupyter notebookで学べる。応用例には経済政策をめぐる議論が含まれる。

## 目的・背景

- シカゴ大学のECMA 31150で教えられた、マクロ経済研究の現代的な計量手法を扱う上級学部・修士課程向け講義資料。数学的証明より概念とコーディングを重視するとREADMEにある。

## 依存関係

- READMEは依存環境をenvironment.ymlに定義している。ベイズ例はcmdstanpy経由でStanを使い、CmdStanのインストールも必要。

## 実行条件

- 最近のPython環境が必要。READMEの手順は`conda env create -f environment.yml`、`conda activate ecma31150`。ベイズ例では一度`python -c "import cmdstanpy; cmdstanpy.install_cmdstan()"`を実行する。ノートブックは`code/`フォルダから実行し、図は`code/output/`に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載のコマンドでconda環境を作成・有効化する。ベイズ例を使う場合はCmdStanをインストールし、`code/`内のJupyter notebookを開いて実行する。

## 変更履歴

- 2026-12-22: 初回登録
