---
name: "Newton"
genre: "other"
url: "https://github.com/newton-physics/newton"
repo: "newton-physics/newton"
license: "Apache-2.0"
language: "Python"
created: "2025-04-22"
updated: "2026-12-12"
forks: 838
open_issues: 564
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 239671
archived: false
stars: 6116
flags: []
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2120854293003542658"]
fetched_at: "2026-12-12T09:45:56.055162+00:00"
---

# Newton

## 出来ること

- 公式READMEによると、Newtonはロボティクスやシミュレーション研究向けのオープンソース物理シミュレーションエンジンで、GPU加速とNVIDIA Warpを基盤とする。MuJoCo、Kamino、Steel、VBD、Implicit MPM、Style3D、Featherstone、XPBD、Semi-Implicitなどのソルバーを共通のシーン記述で扱い、対応するソルバー間の切り替えや、複数ソルバーを組み合わせたシミュレーションができると説明されている。OpenUSD・MJCF・URDFのインポート、GPU衝突処理、センサー、逆運動学、アクチュエーター、コントローラー、対話型ビューアーも挙げられている。

## 目的・背景

- 公式READMEでは、Newtonをロボティクスおよびシミュレーション研究向けにコミュニティが開発・保守するプロジェクトと説明している。Disney Research、Google DeepMind、NVIDIAが開始し、Linux Foundationのプロジェクトとなっている。

## 依存関係

- 公式READMEはNewtonがNVIDIA Warp上に構築されていると説明している。ローカルCUDA Toolkitのインストールは不要と記載されている。

## 実行条件

- 公式README記載の要件はPython 3.11以上。対応OSはLinux（x86-64、aarch64）、Windows（x86-64）、macOS（CPUのみ）。GPU実行にはTuring世代以降のNVIDIA GPUとR580以降のドライバー（CUDA 13）が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のクイックスタート：`pip install "newton[examples]"` を実行し、続けて `python -m newton.examples` を実行する。

## 変更履歴

- 2026-12-12: 初回登録
