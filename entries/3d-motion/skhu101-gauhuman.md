---
name: "GauHuman"
genre: "3d-motion"
url: "https://github.com/skhu101/GauHuman"
flags: ["unverified"]
risk_notes: "速度は作者の報告値であり、測定条件はREADMEに記載されていない。ライセンスはS-Lab Licenseと記載されているが、具体的な利用条件は添付READMEだけでは確定できない。任意の単眼動画を直接入力する手順や対応OSもREADMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "skhu101/GauHuman"
stars: 426
forks: 42
open_issues: 2
size_kb: 28469
language: "Python"
created: "2023-11-29"
updated: "2024-07-04"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133653205816910045"]
fetched_at: "2026-12-25T01:49:06.562306+00:00"
---

# GauHuman

## 出来ること

- 単眼人物動画から関節付きGaussian Splattingを学習する公式研究実装。ZJU-Mocap-RefineとMonoCapでの学習・評価手順を提供する。作者は学習1〜2分、描画最大189 FPSと報告している。

## 目的・背景

- CVPR 2024の研究実装。人物動画から関節動作に対応するGaussian表現を学習する。投稿にあるスキニング重みの最適化や点の統合の詳細は、添付READMEでは確認できない。

## 依存関係

- Python 3.8、PyTorch 2.0.0、torchvision 0.15.0、torchaudio 2.0.0、CUDA 11.8、diff-gaussian-rasterization、simple-knn、KNN_CUDA 0.2。追加依存はrequirement.txtを参照。

## 実行条件

- NVIDIA GPUが必要。READMEはAnacondaでの環境構築を推奨する。ZJU-Mocap-RefineまたはMonoCapのデータセットと、別途登録して取得する中立SMPLモデルを用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従ってConda環境と依存関係を構築する。データセットを準備し、SMPL_NEUTRAL.pklをREADMEの構成例に従いassets/に配置する。ZJU-Mocap-Refineでは `bash run_zju_mocap_refine.sh` で学習し、`bash eval_zju_mocap_refine.sh` で評価する。MonoCapでは `bash run_monocap.sh` と `bash eval_monocap.sh` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
