---
name: "PySCF"
genre: "other"
url: "https://github.com/pyscf/pyscf"
repo: "pyscf/pyscf"
license: "Apache-2.0"
stars: 1760
language: "Python"
created: "2014-05-02"
updated: "2026-12-30"
forks: 819
open_issues: 250
commits_30d: 47
commit_cadence: "daily"
commits_90d: 100
size_kb: 95011
archived: false
flags: ["unverified"]
risk_notes: "投稿者は計算化学ツールとして紹介していますが、READMEだけでは投稿中の「computational chemistry」の具体的な範囲や、AI・材料発見への適用を確認できません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138365255017439453"]
fetched_at: "2026-12-31T18:47:48.385906+00:00"
---

# PySCF

## 出来ること

- PySCFはPythonベースの化学シミュレーションフレームワークです。READMEは密度汎関数の評価を外部ライブラリに委ねると説明しています。

## 目的・背景

- 化学シミュレーション用のオープンソース・フレームワークとして公開されています。投稿者は、計算ツールが研究者による可能性の探索を助ける一方、実験検証を置き換えるものではないと述べています。

## 依存関係

- READMEには、基本パッケージの導入に `pip install pyscf`、近年開発された機能に `pip install pyscf-forge`、拡張機能一式に `pip install pyscf[all]`、個別拡張に `pip install pyscf[dispersion]` とあります。密度汎関数計算ではLibxcまたはXCFunなどの外部ライブラリを利用した場合、該当ライブラリの引用も必要とされています。

## 実行条件

- READMEに記載された導入方法はPythonのpipを使用します。対応OS、必要なPython版、ハードウェア要件は、添付READMEでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本導入コマンドは `pip install pyscf` です。追加機能が必要な場合は、READMEに記載された `pyscf-forge` または拡張指定を確認してください。

## 変更履歴

- 2026-12-31: 初回登録
