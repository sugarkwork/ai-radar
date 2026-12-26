---
name: "D-FINE-seg"
genre: "model-serving"
url: "https://github.com/ArgoHA/D-FINE-seg"
repo: "ArgoHA/D-FINE-seg"
license: "Apache-2.0"
stars: 251
forks: 43
open_issues: 0
size_kb: 16599
language: "Python"
created: "2025-01-21"
updated: "2026-12-23"
archived: false
commits_30d: 21
commits_90d: 77
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2124019981893464570"]
fetched_at: "2026-12-26T09:32:01.727669+00:00"
---

# D-FINE-seg

## 出来ること

- 物体検出、キーポイント推定、インスタンスセグメンテーション、セマンティックセグメンテーションを同一コードベースで扱うフレームワーク。タスクは設定の `task` で選択でき、READMEには学習、エクスポート、複数バックエンドでの推論、RGBとthermal／depth／NIRを組み合わせた入力の説明がある。TensorRT向けC++コアについて、4タスクとCUDAによる前後処理を扱うと記載。

## 目的・背景

- READMEによると、2025年にD-FINE向けセグメンテーションヘッドとして始まり、4タスクを扱うフレームワークへ拡張された。検出コアはD-FINE論文に基づき、セグメンテーションおよびキーポイントのヘッド、学習、エクスポート、推論は独自実装と説明されている。

## 依存関係

- READMEの導入例は `pip install dfine-seg`。基本パッケージの依存としてtorch、torchvision、opencv、hydra、wandb、albumentationsなどを挙げる。エクスポート用、TensorRT用、SAM3自動ラベル付け用の追加依存はextrasで分かれている。

## 実行条件

- READMEでは推論・学習用の基本導入と、ONNX／OpenVINO／CoreML、TensorRTなどの追加バックエンドを案内。TensorRT用パッケージはLinux x86_64向けとされ、JetsonではJetPackのTensorRTを使う説明がある。TensorRTエンジンは対象GPU上で構築すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い `pip install dfine-seg` で導入し、Pythonから `from dfine_seg import load_model, read_image, Visualizer` を読み込む。`model = load_model("s")` のようにモデルを指定し、`img = read_image("path/to/image.jpg")`、`out = model(img)[0]` で推論する。パスは自分の画像とチェックポイントに置き換える。

## 変更履歴

- 2026-12-26: 初回登録
