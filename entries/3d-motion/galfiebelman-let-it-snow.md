---
name: "Let it Snow! Animating 3D Gaussian Scenes with Dynamic Weather Effects via Physics-Guided Score Distillation"
genre: "3d-motion"
url: "https://github.com/galfiebelman/let-it-snow"
repo: "galfiebelman/let-it-snow"
license: "MIT"
stars: 4
language: "Python"
created: "2025-04-02"
updated: "2026-09-16"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 523343
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124223825868935424"]
fetched_at: "2026-12-26T15:39:40.336021+00:00"
---

# Let it Snow! Animating 3D Gaussian Scenes with Dynamic Weather Effects via Physics-Guided Score Distillation

## 出来ること

- READMEでは、3D Gaussian Splattingで再構成した静的シーンに、雪・雨・霧・砂嵐などの動的な天候表現を加える手法を説明しています。Gardenシーンに雪を加える例では、シーン準備、MPM物理シミュレーション、Physics-Guided Score Distillationによる最適化、動画レンダリングまでのコマンドを掲載しています。

## 目的・背景

- READMEの説明では、物理シミュレーションの動きの事前情報だけでは写実性が不足し、Video-SDSだけでは複数粒子の一貫した動きを作りにくいという課題に対し、物理ガイダンスとVideo-SDSを組み合わせて粒子の動きと見た目を最適化します。効果や比較結果は著者による説明です。

## 依存関係

- READMEのセットアップ手順はconda環境ファイル、requirements.txt、CUDA拡張をコンパイルするGaussian rasterizationおよびsimple-knnサブモジュールを使います。シーンメッシュ抽出には別途2d-gaussian-splattingのクローンが必要です。オプションの背景雪強化ではClimateNeRFを使います。

## 実行条件

- READMEはCUDA拡張のビルドを案内し、CUDA_HOMEが環境内のツールキットと異なる場合はconda環境を指すよう指定しています。Gardenの例ではMip-NeRF 360データ、学習済みGaussianシーン、抽出したメッシュを用意します。README記載の手順・効果について、ここでは独立した実機検証をしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGarden・雪の例：conda環境を作成し、CUDA拡張とrequirements.txtをインストール。Mip-NeRF 360のGardenを取得し、`train.py`で3DGSを学習、`prepare_scene.py`で地面を推定します。別の2d-gaussian-splatting環境でメッシュを抽出して所定位置へコピーし、`simulate.py`でMPMシミュレーション、`optimize.py`で粒子の動きと見た目を最適化、`render.py`で動画を出力します。

## 変更履歴

- 2026-12-26: 初回登録
