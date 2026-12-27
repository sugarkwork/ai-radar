---
name: "Motion Mamba 2.0"
genre: "3d-motion"
url: "https://github.com/AIGeeksGroup/MotionMamba2.0"
repo: "AIGeeksGroup/MotionMamba2.0"
license: "Apache-2.0"
stars: 62
language: "Python"
created: "2026-08-03"
updated: "2026-11-30"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 564704
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2131411183798485333"]
fetched_at: "2026-12-27T17:01:59.996048+00:00"
---

# Motion Mamba 2.0

## 出来ること

- テキスト、動作履歴、空間制約を条件として、ヒューマノイド動作を52フレーム単位・25 FPSで逐次生成する。READMEでは、ルート動作と関節を含む身体動作の2段階生成、直近の特徴を保持するKVキャッシュ、圧縮した履歴を保持するMamba状態、Persistent Content Memory（PCM）の利用を説明している。

## 目的・背景

- 長期のヒューマノイド制御を目的とする研究実装。READMEは、現在の動作履歴や生成範囲を超える空間制約を条件にして動作を継続生成する構成を示している。

## 依存関係

- Python依存関係はpyproject.tomlに記載。学習・評価には別途モデル重み、モーションデータ、G1 codecと正規化統計、G1スケルトン等のリソースが必要。シミュレーションには追加のPythonパッケージ、Node.js/npm、tmux、TensorRT、ONNX Runtime、別途導入するSONIC physics/policy stackが必要とREADMEにある。

## 実行条件

- README記載の基本環境はLinux、Python 3.11、NVIDIA CUDA GPU。CUDAドライバーと互換性のあるPyTorchを導入し、triton==3.5.1とプロジェクトをインストールする手順が示されている。環境、コンパイル済みバイナリ、データセット、モデル重みは別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの学習手順では、モーションデータ、JSONL index、キャッシュ済みテキスト特徴を準備し、configs/paths.envとconfigs/training_motion_mamba2.yamlのパス・設定を整えた後、`python -m scripts.training_motion_mamba2 --mamba_transformer_pcm`を実行する。評価例は、モデル/frontendのパスとMM2_OUTPUT_PATHを設定して`python -m scripts.evaluate --domain all`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
