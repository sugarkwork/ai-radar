---
name: "RfD-Net"
genre: "other"
url: "https://github.com/GAP-LAB-CUHK-SZ/RfDNet"
repo: "GAP-LAB-CUHK-SZ/RfDNet"
license: "MIT"
language: "Python"
created: "2021-04-01"
updated: "2024-04-11"
stars: 213
forks: 25
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 28245
archived: false
flags: ["unverified"]
risk_notes: "unverified。記載された手順の実用性・再現性は独立に確認していません。デモ用の事前学習済み重みやデータセットの取得条件、環境ごとの動作状況は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137073493737156858"]
fetched_at: "2026-12-27T16:25:02.919073+00:00"
---

# RfD-Net

## 出来ること

- 不完全な3Dシーン点群から物体を認識し、インスタンスごとのメッシュを出力します。READMEでは、デモ入力に対する推論、テストセットの生成、生成結果の可視化と評価方法を案内しています。

## 目的・背景

- CVPR 2021論文「RfD-Net: Point Scene Understanding by Semantic Instance Reconstruction」の実装です。READMEによると、ScanNetの入力点群とScan2CADの注釈付きインスタンスCADモデルを用い、ShapeNetCore.v2のCADモデルをScanNet内の物体に位置合わせしたものを学習時のground truthとして使います。

## 依存関係

- README記載の環境はPython 3.6、PyTorch 1.7.1、cudatoolkit 11.0です。外部ライブラリのビルドとPointNet++の導入も案内されています。デモの可視化にはVTKを使います。

## 実行条件

- READMEはconda環境ファイルまたはrequirements.txtによる環境構築を案内しています。デモでは事前学習済み重みを指定のパスに置き、設定ファイルと入力のOFFファイルを指定して実行します。学習・生成・評価にはそれぞれ設定ファイルとデータの準備が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデモ手順では、事前学習済み重みを`out/pretrained_models/pretrained_weight.pth`に置き、`python main.py --config configs/config_files/ISCNet_test.yaml --mode demo --demo_path demo/inputs/scene0549_00.off`を実行します。出力は`demo/outputs`に保存されると記載されています。

## 変更履歴

- 2026-12-27: 初回登録
