---
name: "Looped MoEを図とコードで読む"
genre: "other"
url: "https://github.com/alfredplpl/looped-moe-guide"
repo: "alfredplpl/looped-moe-guide"
stars: 2
forks: 0
open_issues: 0
size_kb: 13
language: "Python"
created: "2026-11-26"
updated: "2026-11-26"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/alfredplpl/status/2126072776675197046"]
fetched_at: "2026-11-26T23:22:19.982976+00:00"
---

# Looped MoEを図とコードで読む

> 出典の確認日時: 2026-11-26 23:21 UTC ～ 2026-11-26 23:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 中央の4層を2周するLooped Transformerと、各トークンを42個のexpertから上位2個へ振り分けるMoEの構成を、図とコードで読めます。READMEは実験でのモデル構成と学習結果も報告しています。

## 目的・背景

- 小さな言語モデルを作る実験で使った構成を説明する資料です。独立8層・実行12層の構成で、中央層の重みを共有する仕組みを扱っています。学習や評価の数値はREADMEに記載された作者の報告です。

## 依存関係

- READMEは `requirements.txt` を使ったインストール手順を示していますが、依存パッケージの内容は提示されたREADME本文では確認できません。

## 実行条件

- READMEのCPU向け手順ではPythonからスクリプトを実行します。乱数初期化した小さなモデルでブロックの実行順、expert選択、共有重みの勾配を観察します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `python -m pip install -r requirements.txt` を実行し、続けて `python walkthrough.py` を実行します。

## 変更履歴

- 2026-12-05: 初回登録
