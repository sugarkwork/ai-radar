---
name: "GTR"
genre: "other"
url: "https://github.com/Intellindust-AI-Lab/GTR"
repo: "Intellindust-AI-Lab/GTR"
license: "MIT"
stars: 209
language: "Python"
created: "2026-07-30"
updated: "2026-12-21"
forks: 17
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 18
size_kb: 40048
archived: false
flags: ["unverified"]
risk_notes: "README記載のタスク対応、性能値、実行手順は作者側の説明であり、独立検証していない。TensorRT 10.16.1.11とRTX 5070 TiでFP32出力に問題が出た報告があり、READMEは既知問題として記載している。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130535412871671968"]
fetched_at: "2026-12-28T18:55:22.449383+00:00"
---

# GTR

## 出来ること

- GTRは物体検出、インスタンスセグメンテーション、姿勢推定、セマンティックセグメンテーション、メートル深度推定向けの視覚バックボーン。READMEには、学習・評価・推論の設定、チェックポイント、ONNXおよびTensorRT推論の説明がある。深度の単位や各タスクの対応はREADMEでの説明。

## 目的・背景

- ゲート付き線形注意、交互の空間スキャン方向、Spatial SwiGLUを組み合わせ、高解像度入力にも対応する効率的な高密度予測を目指すと作者は説明している。

## 依存関係

- READMEの参照環境はPython 3.11、CUDA 12.8、PyTorch 2.11.0。依存パッケージはrequirements.txtから導入する。任意でCUDA GLA拡張をビルドでき、拡張を使わない場合はflash-linear-attentionのTritonカーネルにフォールバックすると記載されている。

## 実行条件

- READMEはLinuxシェル形式の導入手順を掲載し、データセットとしてCOCO、Cityscapes、NYU、DOTAの所定のディレクトリ配置を示す。CUDA拡張のビルドは任意。TensorRT推論には既知問題の記載があるため、対象環境での利用条件と出力は確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして移動し、`pip install -r requirements.txt`を実行する。任意で`bash engine/gtr/backbone/csrc/build.sh`を実行してCUDA GLA拡張をビルドする。チェックポイントはREADME記載のHugging Faceリポジトリから`hf download Phoenix8125/GTR --local-dir weights`で取得する。学習・評価にはREADME記載のデータ配置とconfigs内の設定を使う。

## 変更履歴

- 2026-12-28: 初回登録
