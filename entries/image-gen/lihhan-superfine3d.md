---
name: "SuperFine3D"
genre: "image-gen"
url: "https://github.com/Lihhan/SuperFine3D"
flags: ["unverified"]
risk_notes: "README記載の性能値・機能説明は作者側の報告で、独立した実機検証は未確認。READMEの導入条件はRTX PRO 6000 Blackwell（96 GB）等に限定した記載で、他環境での再現性は不明。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "Lihhan/SuperFine3D"
stars: 12
forks: 0
open_issues: 0
size_kb: 811777
language: "Python"
created: "2026-11-20"
updated: "2026-12-02"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 47
commit_cadence: "monthly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2130346675638059050"]
fetched_at: "2026-12-29T02:20:48.049900+00:00"
---

# SuperFine3D

## 出来ること

- 入力画像から高解像度の3D形状を生成し、粗い形状から段階的に細部を加える研究プロジェクト。READMEでは、入力画像から推定した表面法線をメッシュの補正に使い、共有のrefinement networkで解像度を上げる構成を説明している。README記載の機能・性能は作者側の報告で、独立検証は未確認。

## 目的・背景

- 学習時の512³/1024³の表現ペアで学習した共有refinement operatorを再帰的に再利用し、1024³から2048³、4096³へと学習解像度を超えて形状を詳細化することを目的としている。

## 依存関係

- READMEの導入手順にはPython 3.10、CUDA 12.8、PyTorch 2.9.0、TRELLIS.2の指定コミット（75fbf01）とCUDA拡張が記載されている。依存パッケージの全容はREADME内のrequirements.txtにも指定されている。

## 実行条件

- READMEではRTX PRO 6000 Blackwell GPU（sm_120、96 GB）でテストしたと記載。別環境での対応・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationに従い、Python 3.10の仮想環境を用意し、CUDA 12.8向けPyTorch 2.9.0とrequirements.txtを導入する。TRELLIS.2を指定コミット75fbf01で取得し、README記載のCUDA拡張をビルドする。推論スクリプトとしてscripts/infer.sh（画像からメッシュ）およびscripts/infer_dual.sh（2枚の写真からメッシュ）が案内されている。

## 変更履歴

- 2026-12-29: 初回登録
