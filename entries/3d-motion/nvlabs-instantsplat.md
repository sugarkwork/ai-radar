---
name: "InstantSplat"
genre: "3d-motion"
url: "https://github.com/NVlabs/InstantSplat"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 冒頭はMip-Splatting対応と述べるが、TODOではSupport Mip-Splattingが未完了になっている。 README冒頭はMip-Splatting対応と記載する一方、TODOでは未完了。対応状況は不明。ライセンスも添付資料では確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "NVlabs/InstantSplat"
stars: 1721
forks: 154
open_issues: 46
size_kb: 85681
language: "Python"
created: "2024-05-13"
updated: "2025-05-05"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133494915296329832"]
fetched_at: "2026-12-25T05:46:31.548822+00:00"
---

# InstantSplat

## 出来ること

- 少数視点の画像からGaussian Splattingを用いてシーンを再構成する。READMEには視点補間による動画出力と、正解データを使った評価の手順がある。3D-GSと2D-GSに対応すると記載されている。

## 目的・背景

- 少数の画像を用いた大規模シーンの再構成を目的とする研究実装。処理速度や再構成品質は本調査では実測していない。

## 依存関係

- READMEの導入例はPyTorch、torchvision、CUDA、requirements.txtの依存パッケージ、simple-knn、diff-gaussian-rasterization、fused-ssimを使用する。MASt3Rの事前学習済みチェックポイントも指定されている。

## 実行条件

- Condaの例ではPython 3.10.13、CMake 3.14.0、PyTorch用CUDA 12.1を指定し、CUDA版は環境に合わせて選ぶよう案内している。Dockerイメージを使う手順もある。OSとGPUメモリの最低要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いサブモジュール込みで取得し、MASt3Rチェックポイントと依存関係を配置する。画像をassets/examples/<scene_name>/imagesに置き、scripts/run_infer.shを実行する。正解データ付き評価にはscripts/run_eval.shを使用する。

## 変更履歴

- 2026-12-25: 初回登録
