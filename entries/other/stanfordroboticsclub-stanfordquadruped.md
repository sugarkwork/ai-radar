---
name: "Stanford Quadruped"
genre: "other"
url: "https://github.com/stanfordroboticsclub/StanfordQuadruped"
repo: "stanfordroboticsclub/StanfordQuadruped"
flags: ["unverified"]
risk_notes: "READMEはPupper v1のサポート終了を明記している。ビルド手順は外部のドキュメントへの案内のみで、この確認では内容を取得していない。"
stars: 1842
forks: 671
open_issues: 24
size_kb: 30231
language: "Python"
created: "2020-01-27"
updated: "2024-10-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:31:55.334334+00:00"
---

# Stanford Quadruped

## 出来ること

- READMEの説明では、Stanford PupperとStanford Woofer向けのコードを提供し、四足ロボットのトロット、歩行、ジャンプを扱う。これはREADMEに記載された機能説明で、独立した動作確認結果ではない。

## 目的・背景

- READMEは、Pupper v1のサポート終了を告知し、新版Pupper v3の開発に注力すると説明している。リポジトリの概要では、コードをRaspberry Piベースの四足ロボット向けとしている。

## 依存関係

- READMEの説明では、ハードウェアインターフェースがPythonのpigpiodバインディングを使い、PWM信号を生成する。ジョイスティック入力にはPS4コントローラーをBluetoothで接続する構成が記載されている。

## 実行条件

- READMEの記載上、ロボットコードはRaspberry Pi上で実行し、モーターにPWM信号を送る。実際に必要なOSやバージョンなどの詳細条件は、README本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは実行の中心を `run_robot.py` と説明し、ジョイスティック用に別プログラム `joystick.py` を挙げている。組み立て、ソフトウェア導入、部品表などの手順はPupperドキュメントへの案内があるが、その内容はここでは確認していない。

## 変更履歴

- 2026-12-22: 初回登録
