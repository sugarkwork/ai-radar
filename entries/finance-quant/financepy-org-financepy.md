---
name: "FinancePy"
genre: "finance-quant"
url: "https://github.com/FinancePy-Org/FinancePy"
repo: "FinancePy-Org/FinancePy"
license: "GPL-3.0"
stars: 3285
language: "Python"
created: "2019-10-27"
updated: "2026-12-21"
forks: 505
open_issues: 22
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 163894
archived: false
flags: ["unverified"]
risk_notes: "READMEは無保証とし、取引・投資・リスク管理の判断に使う前に計算結果を独立に確認するよう記載しています。数値結果は規約、カーブ構築、補間、モデル仮定などにより他システムと異なる場合があります。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135120122528297327"]
fetched_at: "2026-12-21T23:42:20.141075+00:00"
---

# FinancePy

## 出来ること

- 債券、株式、外国為替、金利、信用関連の金融商品・デリバティブについて、評価とリスク分析を行うPythonライブラリです。割引カーブ、価格入力、ボラティリティ構造などの市場データや、日付・カレンダー・スケジュール関連の機能も扱います。製品やモデルによって対応範囲は異なります。

## 目的・背景

- READMEでは、価格評価の実装を調べ、理解し、拡張できるようにすることを目的として説明しています。利用対象としてクオンツ、リスク管理担当者、トレーダー、教育関係者、学生を挙げています。

## 依存関係

- Numbaを使用するモデルがあり、初回利用時にコンパイルとキャッシュのため時間がかかる場合があるとREADMEに記載されています。その他の依存関係は添付READMEでは確認できません。

## 実行条件

- READMEのQuick startはPython環境で `python -m pip install financepy` を実行する手順です。対応PythonバージョンやOSの具体的な条件は添付READMEでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m pip install financepy` でインストールします。
2. `from financepy.utils import Date` を読み込み、`Date(19, 2, 2026).add_days(2)` のように日付処理を試します。
3. 評価例はREADMEから案内されているexample scriptsまたはJupyter notebooksを参照します。

## 変更履歴

- 2026-12-22: 初回登録
