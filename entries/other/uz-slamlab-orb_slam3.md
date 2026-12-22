---
name: "ORB-SLAM3"
genre: "other"
url: "https://github.com/UZ-SLAMLab/ORB_SLAM3"
repo: "UZ-SLAMLab/ORB_SLAM3"
stars: 9325
forks: 3228
open_issues: 580
size_kb: 183277
language: "C++"
created: "2020-07-18"
updated: "2024-07-24"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:03:55.661925+00:00"
---

# ORB-SLAM3

## 出来ること

- 単眼・ステレオ・RGB-DカメラによるVisual SLAM、Visual-Inertial SLAM、Multi-Map SLAMを提供する。ピンホールおよび魚眼レンズモデルに対応するとREADMEは説明する。

## 目的・背景

- カメラ画像と必要に応じてIMUの情報を使い、自己位置推定と地図作成を行う。READMEにはEuRoCとTUM-VIの実行例がある。精度・頑健性の比較は著者の主張で、独立実測は未確認。

## 依存関係

- C++11またはC++0xコンパイラ、Pangolin、OpenCV 3.0以上、Eigen3 3.1.0以上。変更版DBoW2とg2oはThirdpartyに同梱。軌跡と真値の位置合わせにはPythonとNumPyを使用する。ROSの例は任意。GPLv3で公開され、非公開の商用版は著者への問い合わせが案内されている。

## 実行条件

- READMEではUbuntu 16.04と18.04でテストしたと記載。ROSの例はUbuntu 18.04上のMelodicでテスト済みと著者が説明する。他OSでのビルド成功は確認できない。独自カメラではキャリブレーションと設定ファイル、デモの調整が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係を導入後、READMEの手順で取得・ビルドする。
```bash
git clone https://github.com/UZ-SLAMLab/ORB_SLAM3.git ORB_SLAM3
cd ORB_SLAM3
chmod +x build.sh
./build.sh
```
EuRoCを試す場合はASL形式のシーケンスを展開し、euroc_examples.shのpathDatasetEurocを設定する。READMEは実行コマンドを `./euroc_examples` と記載している。

## 変更履歴

- 2026-12-22: 初回登録
