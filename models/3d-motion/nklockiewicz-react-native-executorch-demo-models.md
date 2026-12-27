---
name: "Depth Anything 3 ExecuTorchスキャナー用モデル"
genre: "3d-motion"
url: "https://huggingface.co/nklockiewicz/react-native-executorch-demo-models"
model: "nklockiewicz/react-native-executorch-demo-models"
license: "apache-2.0"
downloads: 128
likes: 0
created: "2026-09-01"
updated: "2026-10-27"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2132015162617954555"]
fetched_at: "2026-12-27T02:57:46Z"
---

# Depth Anything 3 ExecuTorchスキャナー用モデル

## 出来ること

- Depth Anything 3のDA3-BASE/SMALLをExecuTorch向けに書き出したモデルを配布。8枚の画像をまとめて入力し、各画像のdepth・confidenceと、view 0基準のカメラposeを出力する。作者のスキャナーアプリではposeから画素を共通空間へ投影し、confidence・depth edge・重複点を処理してGaussian splatとして表示する。

## 目的・背景

- 作者のReact Nativeデモアプリで、8枚の写真から端末内で回転表示できる3D点群を生成する用途。モデルカードはDA3のany-viewモデルについて「no SfM and no per-scene optimization」と説明している。

## 収録ファイル

- da3-scanner/coreml/にiOS向けBASE fp16（480 MB）とSMALL fp32（382 MB）、da3-scanner/xnnpack/にAndroid・CPU向けBASE fp32（413 MB）とSMALL fp32（105 MB）を収録。固定入力は8 view・560×420。モデルカードはDA3-SMALL/BASEの重み・コードと書き出し物をApache 2.0としている。

## 実行条件

- 入力はImageNet正規化RGBの(1,8,3,560,420)。作者READMEではiOSにCore ML、AndroidにXNNPACK経路を用意し、アプリのビルドにはiOSのXcode、AndroidのAndroid Studio/SDKが必要。iPhone 16 Proでの約3.1秒（BASE）・約2秒（SMALL）は作者READMEに記載された値。Android実機は未ベンチマークと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者READMEの手順では、対象の周囲を小刻みに移動し、隣り合う写真が重なるように8枚撮るか、ライブラリから8枚選ぶ。写真を420×560に整形して一括推論し、depth・confidence・poseを使って点群化する。アプリはnpm install後にnpx expo run:iosまたはnpx expo run:androidでビルド・起動する。Expo Goは必要なネイティブモジュールを読み込めないとREADMEに記載。

## 変更履歴

- 2026-12-27: 初回登録
