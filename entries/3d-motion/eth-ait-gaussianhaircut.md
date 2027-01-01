---
name: "Gaussian Haircut"
genre: "3d-motion"
url: "https://github.com/eth-ait/GaussianHaircut"
repo: "eth-ait/GaussianHaircut"
license: "unknown"
stars: 307
language: "Python"
created: "2024-07-16"
updated: "2025-01-16"
forks: 26
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 161112
archived: false
flags: ["unverified"]
risk_notes: "README記載のコードライセンスは、3D Gaussian Splatting由来部分がLICENSE_3DGS参照、その他がCC BY-NC-SA 4.0。配布物全体に単一のライセンスを適用できるとは確認できない。READMEは実行環境をCUDA 11.8でのみテストしたとしている。記載された手順の実用性・再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/oimatrixioYT/status/2138272498718228634"]
fetched_at: "2027-01-01T12:48:25.519648+00:00"
---

# Gaussian Haircut

## 出来ること

- 公式READMEによると、単眼動画から髪をストランドに沿った3D Gaussianで再構成し、Blenderを使って最終可視化する。

## 目的・背景

- READMEは、単眼動画向けのストランドベース髪再構成手法の公式実装と説明している。論文とプロジェクトページへのリンクも掲載されている。

## 依存関係

- READMEに明記: CUDA 11.8、Blender 3.6。インストールはリポジトリのinstall.shを実行する。READMEに記載された環境テストはCUDA 11.8のみ。

## 実行条件

- README記載の手順は、動画をraw.mp4としてシーン用ディレクトリに置き、PROJECT_DIRとBLENDER_DIRを設定してrun.shを実行する。READMEはモーションブラーをできるだけ抑えた単眼動画を案内し、中間可視化にTensorBoardを使用するとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDA 11.8とBlender 3.6を用意し、READMEのgit clone、install.sh実行手順でセットアップする。動画をシーンディレクトリ内のraw.mp4にし、PROJECT_DIRとBLENDER_DIRを設定してDATA_PATHを指定しrun.shを実行する。

## 変更履歴

- 2027-01-01: 初回登録
