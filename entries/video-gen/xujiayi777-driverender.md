---
name: "DriveRender"
genre: "video-gen"
url: "https://github.com/XUjiayi777/DriveRender"
repo: "XUjiayi777/DriveRender"
license: "Apache-2.0"
stars: 118
language: "Python"
created: "2026-11-25"
updated: "2026-12-24"
forks: 16
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 1655138
archived: false
flags: ["unverified"]
risk_notes: "READMEはRealityViewでの結果と公開重みをearly previewと明記している。README記載の実験結果や性能は独立実測として確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131932123019763957"]
fetched_at: "2026-12-27T06:44:14.313184+00:00"
---

# DriveRender

## 出来ること

- 記録済みの運転シーンを、別のカメラ軌道に沿った動画として生成するリポジトリ。READMEでは、各ターゲット視点への3D点群投影で動画拡散モデルに幾何情報を与え、1〜4 denoising stepsで生成すると説明している。

## 目的・背景

- 自動運転シミュレーション向けの新規視点合成を目的とする。READMEは、3D Gaussian Splattingのシーンごとの推定や大きな視点変化での可視範囲、動画拡散の反復的なdenoisingコスト、長い系列での外観ドリフトを課題として挙げ、点群投影による幾何条件付けとcoverage-aware warpingを採用したと説明している。これらの効果はREADME上の説明であり、独立検証ではない。

## 依存関係

- READMEのセットアップ手順はConda環境（Python 3.12）とrequirements.txtを使用し、Pi3とGMOSをthird-party toolsとして取得する。共有チェックポイントとしてWan 2.1 VAE、UMT5 text encoder、tokenizerを案内。FlashAttentionは任意で、基本依存のPyTorch SDPAも利用可能と記載されている。

## 実行条件

- 生成にはBF16対応NVIDIA GPUが必要。README記載のテスト環境はPyTorch 2.10、CUDA 12.8。FlashAttentionをローカルビルドする場合はC++ compilerとCUDA toolkit（nvcc）が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の概要：リポジトリをcloneし、Python 3.12のConda環境を作成してrequirements.txtをインストール。Pi3とGMOSを指定先へcloneしてインストールし、用途に合うDriveRenderチェックポイントと共有Wan 2.1ファイルを取得する。推論はモデルとstep数に合うコマンドを選ぶ。具体的な推論コマンドはREADMEのInference節を参照。

## 変更履歴

- 2026-12-27: 初回登録
