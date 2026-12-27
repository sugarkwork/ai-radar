---
name: "PanGaussian"
genre: "other"
url: "https://github.com/alibaba-damo-academy/PanGaussian"
repo: "alibaba-damo-academy/PanGaussian"
license: "unknown"
stars: 18
language: "Python"
created: "2026-12-07"
updated: "2026-12-23"
forks: 2
open_issues: 0
commits_30d: 60
commit_cadence: "daily"
commits_90d: 60
size_kb: 121894
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のライセンス情報はunknown。素材・コードの利用条件は確認できていない。READMEに記載された手順の実機での再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2132007617233129475"]
fetched_at: "2026-12-27T03:28:51.572100+00:00"
---

# PanGaussian

## 出来ること

- 公式READMEによると、登録済みカメラビュー間で2Dマスクを関連付け、凍結したGaussian point cloud上でオブジェクトとパーツの階層を学習する。デスクトップエディタでは、ビュー間で同じ3D点を選択し、画像平面上で移動、全ビューから削除、編集後のシーン全体または選択オブジェクトをPLYとして保存できる。これらはREADMEに記載された機能であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、登録カメラビューにまたがるセグメンテーションを用いたインタラクティブな3Dシーン編集を目的として説明している。入力として、学習済み3D Gaussian Splatting再構成、登録済み画像、2Dマスクを用いる。

## 依存関係

- READMEのインストール手順では、CUDA対応PyTorch、対応するCUDA Toolkitとnvcc、Pythonパッケージ依存関係、およびdiff-gaussian-rasterization-weightサブモジュールのビルドを指定している。マスク生成を行う場合はCropFormerとSAM3をそれぞれ互換性のある独立環境に導入し、ローカルのチェックポイントを指定する。

## 実行条件

- READMEはLinux、Python 3.10以降、NVIDIA GPUを要求し、デスクトップエディタにはOpenGL対応のX11ディスプレイが必要としている。学習用シーンには3DGS point_cloud.ply、画像、登録済みCOLMAPカメラと姿勢、マスクが必要。COLMAPはPINHOLEまたはSIMPLE_PINHOLEを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある基本手順は、リポジトリをcloneし、requirementsとCUDA rasterizerをインストールする。学習済み3DGS、登録画像、COLMAPデータ、マスクを所定のシーン構成に置き、`bash scripts/run_pangaussian.sh scenes/my_scene runs/my_scene --skip-masks --levels 3`を実行する。続いて`python semantic_gui.py --scene scenes/my_scene --output runs/my_scene --exports-dir edits`でエディタを起動する。

## 変更履歴

- 2026-12-27: 初回登録
