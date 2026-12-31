---
name: "handpose3d"
genre: "3d-motion"
url: "https://github.com/TemugeB/handpose3d"
flags: ["unverified"]
risk_notes: "長時間実行では過去フレームの座標を蓄積してメモリ不足になるとREADMEに記載。保存用のappend呼び出しを削除する回避策も案内されている。実用性・再現性は独立確認していない。"
repo: "TemugeB/handpose3d"
stars: 118
forks: 24
open_issues: 1
size_kb: 41337
language: "Python"
created: "2021-06-27"
updated: "2024-05-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2137941722823078276"]
fetched_at: "2026-12-31T11:38:43.537508+00:00"
---

# handpose3d

## 出来ること

- MediaPipeと2台のキャリブレーション済みカメラを使い、手のキーポイントの3D座標を取得するデモ。READMEでは、各フレームの座標は`frame_p3ds`に記録され、キーポイントが見つからない場合は`(-1, -1, -1)`になると説明されている。

## 目的・背景

- 作者は、単眼カメラでは3D座標を得られないため2台のカメラが必要と説明している。ステレオキャリブレーションには作者の別パッケージ、作者の解説記事、またはOpenCVの資料を案内している。

## 依存関係

- README記載の要件はMediapipe、Python 3.8、OpenCV、matplotlib。Mediapipeのインストール例は`pip install mediapipe`。

## 実行条件

- 同梱の短い動画とカメラキャリブレーションパラメータを使う場合は`python handpose3d.py`。カメラIDを指定する例は`python handpose3d.py 0 1`で、使用カメラに合わせてカメラパラメータも更新する。READMEは長時間実行時に座標履歴がメモリを消費する点を注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.8環境にMediapipeをインストールする。2. 同梱データで試す場合は`python handpose3d.py`を実行する。3. Webカメラを使う場合はカメラIDを指定し、対応するカメラパラメータを更新する。3D座標の確認には、生成される`kpts_3d.dat`に対して`python show_3d_hands.py`を実行する。

## 変更履歴

- 2026-12-31: 初回登録
