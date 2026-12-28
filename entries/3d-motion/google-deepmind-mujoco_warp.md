---
name: "MuJoCo Warp (MJWarp)"
genre: "3d-motion"
url: "https://github.com/google-deepmind/mujoco_warp"
repo: "google-deepmind/mujoco_warp"
license: "Apache-2.0"
stars: 1757
language: "Python"
created: "2025-03-17"
updated: "2026-12-23"
forks: 339
open_issues: 126
commits_30d: 92
commit_cadence: "daily"
commits_90d: 100
size_kb: 82980
archived: false
flags: ["unverified"]
risk_notes: "NVIDIA GPUが高速シミュレーションに必要。CPUは開発・デバッグ用。README記載の未対応・実験的機能には、IMPLICITFAST midpoint、PGS、PLUGIN actuator/sensor、Flexの一部が含まれる。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2137285248333557829"]
fetched_at: "2026-12-28T09:49:13.412758+00:00"
---

# MuJoCo Warp (MJWarp)

## 出来ること

- MuJoCoのGPU高速化版物理シミュレーター。ロボティクス研究向けに、剛体接触、ソフトボディ、布、符号付き距離場などを扱う。GPUバッチレンダラーはメッシュ、テクスチャ、高さ場、変形Flex、Gaussian splat、複数カメラ、魚眼投影、照明・影に対応するとREADMEに記載。

## 目的・背景

- MuJoCoシミュレーションをNVIDIAハードウェアで高速に実行するためのMJWarp。Google DeepMindとNVIDIAがNewtonプロジェクトの一部として保守しているとREADMEに記載。

## 依存関係

- READMEによると基本依存はMuJoCo bindings（mujoco-core）。ビューアーと録画ツールにはviewer extraが必要。OptiX利用にはPython 3.12でoptix extraをインストールする。

## 実行条件

- 高速シミュレーションにはNVIDIA GPUが必要。CPUは開発・デバッグに対応。Python 3.12の条件はREADMEでOptiX利用時に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyPIから `pip install mujoco-warp`。リポジトリから試す場合は `git clone https://github.com/google-deepmind/mujoco_warp.git`、`cd mujoco_warp`、`python benchmarks/run.py -f unitree_g1_flat --view`。

## 変更履歴

- 2026-12-28: 初回登録
