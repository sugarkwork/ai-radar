---
name: "pyconformal"
genre: "other"
url: "https://github.com/valeman/pyconformal"
repo: "valeman/pyconformal"
license: "MIT"
stars: 55
language: "Python"
created: "2026-11-20"
updated: "2026-12-25"
forks: 8
open_issues: 3
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 5254
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文では、投稿にあるAI Agent Skillの対応エージェント、80クラスのルーティング、手順や設定を確認できない。ライブラリ本体の掲載として扱い、Skillの機能は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/predict_addict/status/2130663759781748940"]
fetched_at: "2026-12-28T11:53:09.231372+00:00"
---

# pyconformal

## 出来ること

- READMEは、予測区間・予測集合・予測分布・確率較正・リスク制御・較正済み説明を提供すると説明し、回帰、分類、パネルデータ、時系列、コンピュータビジョンなどの手法を列挙している。各手法の保証には限界があるとREADME内で案内されている。

## 目的・背景

- 複数のconformal prediction手法を共通インターフェースで利用するPythonライブラリ。投稿が紹介するAI Agent Skillの目的や内容は、提供されたREADME本文では確認できない。

## 依存関係

- READMEではNumPyを唯一の必須依存としている。[fast] extrasはnumbaを追加する。CatBoostを使うサンプルではcatboostが必要。

## 実行条件

- README記載の対応Pythonは3.10以降。READMEのバッジには3.10、3.12、3.14が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例は `pip install "pyconformal[fast]"`。利用例ではモデルをSplitConformalRegressorに渡し、`fit`、`calibrate`、`predict_interval`の順に呼び出している。

## 変更履歴

- 2026-12-28: 初回登録
