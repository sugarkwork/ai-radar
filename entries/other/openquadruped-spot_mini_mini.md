---
name: "Spot Mini Mini OpenAI Gym Environment"
genre: "other"
url: "https://github.com/OpenQuadruped/spot_mini_mini"
repo: "OpenQuadruped/spot_mini_mini"
license: "MIT"
stars: 958
language: "C++"
created: "2020-03-31"
updated: "2022-10-05"
forks: 195
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 883779
archived: false
flags: ["unverified"]
risk_notes: "READMEの作者は、雇用主とのNDAを尊重するため2020年11月に開発を停止したと記載している。現在の実用性・再現性は未確認。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:14:40.417259+00:00"
---

# Spot Mini Mini OpenAI Gym Environment

## 出来ること

- READMEによると、PyBulletで四足歩行ロボットをシミュレーションでき、Gym環境として強化学習に利用できる。GymやRLを使わない場合は、env_tester.pyで歩容をGUI上で試せる。作者は12点Bezier歩容の実装例を挙げている。

## 目的・背景

- 作者は、実機を損傷するリスクを避けて試行できる、Spot Micro向けの信頼性と汎用性を備えたシミュレーターを目指したと説明している。READMEでは新しいモデルについて、より信頼性の高いURDFと、より正確な慣性計算を特徴として挙げている。

## 依存関係

- README記載の依存関係はROS Melodic、Gazebo、PyTorch、PyBullet、Gym、OpenCV、SciPy、NumPy。

## 実行条件

- READMEにはROS Melodicを使うジョイスティック制御手順と、ジョイスティックなしでPyBullet環境を起動する手順がある。作者は2020年11月に開発を停止したと記載しており、現行環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ジョイスティックなしの場合、READMEの手順は spot_bullet/src に移動して ./env_tester.py を実行すること。PyBulletシミュレーターが起動し、操作項目はスクロールバーで調整できると説明されている。ROSでジョイスティックを使う場合は、README記載のデバイス確認・権限設定とlaunchファイルのデバイス指定を行い、roslaunch mini_ros spot_move.launch を実行する。

## 変更履歴

- 2026-12-21: 初回登録
