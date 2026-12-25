---
name: "MotionBricks"
genre: "3d-motion"
url: "https://github.com/NVlabs/motionbricks"
repo: "NVlabs/motionbricks"
license: "unknown"
stars: 2055
language: "Python"
created: "2026-04-21"
updated: "2026-10-26"
forks: 194
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 26895
archived: false
flags: ["unverified"]
risk_notes: "READMEはApache 2.0と表示していますが、ライセンスファイル本文は今回の資料に含まれていないため、ライセンス条件の詳細は未確認です。README記載の動作環境はWindows/Linux（x86-64）、NVIDIA GeForce RTX 4090でのテスト例です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tetumemo/status/2123759522733056044"]
fetched_at: "2026-12-25T22:49:59.864453+00:00"
---

# MotionBricks

## 出来ること

- READMEによると、MotionBricksはキャラクターとロボットをリアルタイムにアニメーションするモジュラー型の潜在生成モデル。直近4つのポーズと最大4つの目標ポーズの間を補間し、SOMA人体モデルとUnitree G1向けの事前学習済みモデル、Pythonランタイム、InbetweenerとScene Previewのデモ、Smart Primitiveとシーンの編集ツールを提供する。READMEは生成を30 Hzと説明している。

## 目的・背景

- READMEでは、目標ポーズから動きへの遷移を生成し、複数回の生成をつないで連続モーションにする構成を説明している。目標ポーズをアプリケーション側で決めることで、キーフレームアニメーション、移動、物体とのインタラクションに利用できるとしている。これらはREADMEの説明であり、独立した実機評価ではない。

## 依存関係

- README記載のランタイム基盤はWarp、Newton、TensorRT。導入にはGit LFSとuvが必要。

## 実行条件

- TensorRTを使うためNVIDIA GPUが必要。READMEではWindowsとLinux（x86-64）、NVIDIA GeForce RTX 4090でデモをテストしたと記載。初回起動時はモデルと精度ごとにTensorRT planを数分かけて構築し、`.trt-cache/`にキャッシュする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Git LFSとuvを用意してリポジトリを取得し、ルートで`git lfs pull`、`uv sync`を実行する。Inbetweenerは`uv run python -m app.inbetweener_demo`。Scene Previewは`uv run python -m app.scene_preview --scene assets/scenes/soma_gym.scene.json`、またはG1用に`assets/scenes/g1_gym.scene.json`を指定して起動する。

## 変更履歴

- 2026-12-25: 初回登録
