---
name: "Any3R"
genre: "other"
url: "https://huggingface.co/Jingong/Any3R"
model: "Jingong/Any3R"
license: "other"
downloads: 662
likes: 2
created: "2026-10-31"
updated: "2026-11-02"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2131509340767162715"]
fetched_at: "2026-12-27T15:43:22Z"
---

# Any3R

## 出来ること

- 複数画像から、各画像の深度、カメラ姿勢、統合点群を推定するフィードフォワード型3D再構成モデル。ピンホール、魚眼、360°パノラマなど中央カメラの画像を同じシーンに混在させられると作者は説明しています。点群PLY、カメラを含むGLB、姿勢JSON、深度データを出力できます。

## 目的・背景

- 画像上の画素位置だけではレンズごとの視線方向の違いを表せないため、各画素の3D視線方向を示すray fieldを入力し、視線の角度に基づく位置表現と画素が覆う立体角に応じた学習損失を使う設計です。公式資料は、これによりレンズ別の再学習をせず異種カメラ画像を扱うことを狙うと説明しています。

## 収録ファイル

- Hugging Face配布物にはfloat32のSafetensorsモデル重み（約4.58 GB）、config.json、README.md、LICENSEがあります。

## 実行条件

- 公式READMEの手順はPython 3.11、PyTorchとtorchvision、CUDA向けビルドを使う構成です。bfloat16対応GPUを推奨し、float16またはCPUでも推論可能と記載されています。入力画像ごとにカメラ校正から計算したray fieldが必要で、シーンは静的、カメラは中央投影であることが前提です。再構成のスケールは任意です。モデル重みと該当ネットワーク部分は非商用研究用途のライセンスです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、作者のGitHubリポジトリを取得してPython環境を用意し、`Any3R.from_pretrained("Jingong/Any3R")`でモデルを読み込みます。`cameras.from_fov`、COLMAP/OpenCV校正、または`cameras.ERP()`などで各ビューのカメラを指定し、`prepare_views(images, cams, size=512)`で画像とray fieldを準備して`model.infer(views.images, views.rays)`を呼びます。自前計算のray fieldも渡せます。

## 変更履歴

- 2026-12-27: 初回登録
