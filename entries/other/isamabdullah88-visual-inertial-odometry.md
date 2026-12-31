---
name: "First-Principles Visual-Inertial Odometry"
genre: "other"
url: "https://github.com/isamabdullah88/visual-inertial-odometry"
repo: "isamabdullah88/visual-inertial-odometry"
license: "unknown"
stars: 33
language: "Python"
created: "2017-10-27"
updated: "2026-12-29"
forks: 11
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36489
archived: false
flags: ["unverified"]
risk_notes: "READMEのRoadmapでは実機ロボットへのデプロイは未実施です。GitHub API上のライセンス情報はunknownで、利用条件は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/tokufxug/status/2138458805520502794"]
fetched_at: "2026-12-31T07:32:18.030213+00:00"
---

# First-Principles Visual-Inertial Odometry

## 出来ること

- READMEによると、単眼Visual-Inertial Odometry向けのMSCKFをPythonで実装しています。Shi-Tomasi特徴点検出、ピラミッド型Lucas-Kanadeによる追跡、マルチビュー三角測量、EKF更新を含みます。独立した動作検証は行っていません。

## 目的・背景

- READMEでは、VIO/SLAMライブラリや非線形ソルバーフレームワークに依存せず、MSCKFをfirst principlesから実装したものと説明されています。シミュレータでフィルターのパラメータを確認する構成が記載されています。

## 依存関係

- README記載のシミュレータ実行に必要なパッケージはnumpy、scipy、opencv-python、rerun-sdkです。

## 実行条件

- README記載の前提条件はPython 3.10以上です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install numpy scipy opencv-python rerun-sdk` を実行し、リポジトリ内で `python -m simulator.run` を実行します。READMEはRerunでフィルターの動作を可視化すると説明しています。

## 変更履歴

- 2026-12-31: 初回登録
