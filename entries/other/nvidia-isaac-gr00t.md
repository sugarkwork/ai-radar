---
name: "NVIDIA Isaac GR00T"
genre: "other"
url: "https://github.com/NVIDIA/Isaac-GR00T"
repo: "NVIDIA/Isaac-GR00T"
license: "Apache-2.0"
stars: 8516
language: "Python"
created: "2025-03-11"
updated: "2026-12-08"
forks: 1575
open_issues: 363
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 27
size_kb: 73815
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:04:00.241696+00:00"
---

# NVIDIA Isaac GR00T

## 出来ること

- 画像と言語を入力としてロボットの操作動作を生成するVLAモデル。N1.7の事前学習済み重みと参照コードを提供し、独自のロボットデータによる追加学習、推論、評価を扱う。READMEでは相対エンドエフェクタ動作表現による汎化を説明している。効果は作者の報告であり、独立実測は未確認。

## 目的・背景

- 異なるロボット形態や操作環境への適応を目的とする。N1.7はCosmos-Reason2-2Bの視覚言語基盤と連続動作を生成する拡散Transformerを組み合わせる。コードはApache 2.0、モデル重みはNVIDIA Open Model LicenseとREADMEに記載されている。

## 依存関係

- N1.7ではQwen3-VL系のCosmos-Reason2-2BとTransformers 4.57.3を使用。推論にはモデル重みが必要。TensorRTは任意の高速化経路。完全な依存パッケージ一覧は添付範囲では確認できない。

## 実行条件

- READMEでは推論にVRAM 16 GB以上のGPU 1基、追加学習にVRAM 40 GB以上のGPU 1基以上を推奨。Python 3.12。デスクトップGPUはCUDA 12.8、Jetson Thor/OrinはJetPack 7.2とCUDA 13.2、DGX SparkはCUDA 13.0。N1.6が必要な場合はn1d6ブランチを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象GPUに合うPython・CUDA環境を用意する。2. 公式モデル重みと対応するチェックポイントを取得する。3. デモデータまたは自分のデータをGR00T LeRobot形式で準備する。4. 対応するロボット形態で推論する。5. 必要ならlaunch_finetune.pyと動作モダリティ設定で追加学習し、open-loop評価を行う。具体的なインストールコマンドは添付README範囲に含まれていない。

## 変更履歴

- 2026-12-22: 初回登録
