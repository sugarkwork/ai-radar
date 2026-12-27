---
name: "MotionBrain — Real-Time Neural Character"
genre: "3d-motion"
url: "https://github.com/ASHR12/motionbricks-showcase"
repo: "ASHR12/motionbricks-showcase"
license: "MIT"
stars: 17
language: "TypeScript"
created: "2026-11-21"
updated: "2026-11-22"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 11929
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131313048757440718"]
fetched_at: "2026-12-27T18:48:15.678485+00:00"
---

# MotionBrain — Real-Time Neural Character

## 出来ること

- NVIDIA MotionBricks（SOMA）の動作モデルを使う3Dキャラクターのブラウザデモ。READMEによると、操作入力と障害物に応じた移動やアクションを表示し、事前生成モーションとローカルONNX推論のモードを備える。操作や効果の詳細はREADME記載の作者説明で、独立した動作検証ではない。

## 目的・背景

- READMEでは、手作業で用意した複数のアニメーションループに代えて、入力やシーン内の障害物に応じたニューラルモーションを扱うデモとして説明されている。

## 依存関係

- README記載の構成は、NVIDIA MotionBricks（SOMA）ONNXモデル、ONNX Runtime、Three.js r174、Vite、Python、Blender 5.2。PS5 DualSense入力にはWebHIDと`ps5-controller-webhid`を使用すると記載。

## 実行条件

- READMEでは、Live ONNXモードはローカルPythonサーバーとApple Silicon CPUでの実行を想定し、NVIDIA GPU・CUDA・TensorRTは不要と説明。Pre-Bakedモードは静的ブラウザデプロイで利用できると記載されている。実行環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順概要：1. Pythonの`ThreadingHTTPServer`でONNX Runtime CPUサーバーを起動する。2. ブラウザでデモを開き、Pre-BakedまたはLive ONNXモードを選ぶ。3. キーボード・マウス、または接続したDualSenseでキャラクターを操作する。Live ONNXではREADME記載の`python3 server/api.py`をローカルで実行する。

## 変更履歴

- 2026-12-27: 初回登録
