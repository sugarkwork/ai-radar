---
name: "H2-DETR"
genre: "eval"
url: "https://github.com/Intellindust-AI-Lab/H2-DETR"
repo: "Intellindust-AI-Lab/H2-DETR"
license: "unknown"
stars: 97
language: "Python"
created: "2026-12-09"
updated: "2026-12-23"
forks: 11
open_issues: 4
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 352
archived: false
flags: ["unverified"]
risk_notes: "READMEに掲載されたAPと遅延は作者の報告値で、独立測定ではない。TensorRT v10.6、NVIDIA T4、batch size 1、FP16の条件付き。Objects365追加事前学習モデルの重みは未公開とREADMEに記載。ライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2132160368961327612"]
fetched_at: "2026-12-26T23:47:42.797010+00:00"
---

# H2-DETR

## 出来ること

- 物体検出とインスタンスセグメンテーションを行うH2-DETRの実装。READMEにはCOCO2017およびVisDrone2019-DETの検証結果が掲載され、COCO2017の物体検出ではH2-DETR-Sが53.1 AP / 5.20 ms、H2-DETR-Lが57.9 AP / 10.28 msと報告されている。遅延はT4、batch size 1、FP16、TensorRT v10.6の条件。

## 目的・背景

- READMEはH2-DETRを「Hierarchical Hybrid Vision Transformer for Real-Time Object Detection」と説明している。

## 依存関係

- READMEの導入手順ではPython 3.11のconda環境を作成し、requirements.txtから依存パッケージをインストールする。個別パッケージの一覧はここで確認できたREADME抜粋に含まれていない。

## 実行条件

- README記載の推論例は、設定ファイル、学習済みcheckpoint、入力画像を指定してPyTorch推論スクリプトを実行する。デバイスはcudaまたはcpuを選択できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- condaでPython 3.11環境を作り、`pip install -r requirements.txt`を実行する。続いて、画像とcheckpointのパスを指定して `python tools/inference/torch_inf.py -c configs/h2detr/h2detr_l.yml -r path/to/h2detr_l.pth -i path/to/your/image.jpg` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
