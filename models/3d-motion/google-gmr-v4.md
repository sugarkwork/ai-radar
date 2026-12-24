---
name: "Google GMR v4 (GNM Mesh Regressor)"
genre: "3d-motion"
url: "https://huggingface.co/google/gmr-v4"
model: "google/gmr-v4"
license: "apache-2.0"
downloads: 116328
likes: 208
created: "2026-12-16"
updated: "2026-12-16"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133827103393296435"]
fetched_at: "2026-12-24T08:33:20Z"
---

# Google GMR v4 (GNM Mesh Regressor)

## 出来ること

- 顔のクロップ画像から、GNM v4頭部モデル用のidentity係数（253個）、expression係数（383個）、4関節の回転、カメラ空間の位置を推定する。単一画像の推定結果はGNM頭部メッシュの生成・再構成に利用できる。Googleは、動画で人物ごとのidentityを一貫させたり時間方向の滑らかさを加えたりする用途には、別途ランドマーク検出とfitterを組み合わせる構成も案内している。

## 目的・背景

- GNM Mesh Regressor（GMR）は、GoogleのGNM v4頭部モデルに渡す初期パラメータを画像から推定するViTベースのモデル。Googleのモデルカードでは、評価データにおけるフレーム単位の3D再構成誤差を、root-aligned MPVE 6.00 mm、neutral-pose MPVE 3.06 mmと報告している。評価セットは149人・7,282動画系列（52,283フレーム）と記載されている。これらは配布者による評価報告であり、独立に再測定した値ではない。

## 収録ファイル

- FP32のTFLiteモデル（約1.87 GB）と、クロップ設定・対象GNMスキーマ・推論シグネチャ等を記述したmetadata.jsonを配布。Googleのモデルカードによると、ライセンスはApache-2.0。

## 実行条件

- Google公式READMEはPython 3.12以上を案内し、GMR用の依存パッケージを含むインストール例として `pip install -e ".[predict-all]"` を掲載。GMRモデルは初回利用時に重みを取得し、ローカルにキャッシュする。TFLite入力はuint8 RGBの252×252顔クロップ（バッチサイズ1）。カメラ内部パラメータを使う推論シグネチャもある。3D表示例で使うMitsubaのCPUレンダラーにはLLVMが必要で、動画例にはffmpegが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、`GMRModel.from_remote(...)` でV4・HEAD・VIT_LARGEのモデルを読み込み、顔クロップを `predict` に渡してidentity・expression・rotation・translationを得る。カメラ内部パラメータも使う場合は `signature="inference_with_camera_to_image"` を指定し、クロップ座標系のintrinsicsを渡す。得た係数とポーズを `GNM.from_remote(...)` で読み込んだGNM v4頭部モデルに渡して頂点を生成する。単一画像からの結果には時間方向の平滑化は含まれない。

## 変更履歴

- 2026-12-24: 初回登録
