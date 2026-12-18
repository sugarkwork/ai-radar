---
name: "ShadeNet-5"
genre: "image-gen"
url: "https://huggingface.co/singam96/ShadeNet-5-35M"
model: "singam96/ShadeNet-5-35M"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価数値は作者による23枚のheld-out画像とMarigold-V2擬似ラベルでの報告で、ベンチマーク品質ではないと作者自身が記載。実利用環境での再現性・性能は未確認。"
downloads: 134
likes: 33
created: "2026-11-14"
updated: "2026-11-15"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/toyxyz3/status/2121914683787739450"]
fetched_at: "2026-12-18T17:15:14Z"
---

# ShadeNet-5

## 出来ること

- 作者のモデルカードによると、1枚のRGB写真からアルベド、相対深度、表面法線の3種のマップを推定する。出力は7チャンネルで、各マップの値域は[-1, 1]。シェーディング出力は含まれない。

## 目的・背景

- 単一画像の逆レンダリング／intrinsic decompositionを行うモデル。作者は、凍結したDINOv2 ViT-S/14を含むフィードフォワードネットワークと説明している。

## 収録ファイル

- 作者の案内では、ONNX推論用の量子化MIXモデルは`onnx/shadenet5_mix_int4_int8.onnx`（31.4 MB）、推論スクリプトは`inference/`内。refiner用ファイルやPyTorchチェックポイントもモデルカードに記載されている。

## 実行条件

- モデルカード記載の推奨手段はONNXエクスポートと`inference/`内のスクリプト。依存パッケージは`onnxruntime numpy pillow torch huggingface_hub`。ONNXモデルの入力は448×448のRGB画像で、値域[-1, 1]。写真フォルダを指定する例では、長辺を448に縮小し、短辺側を画像端の反射で埋めた後に出力を元の形に戻す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例：`pip install onnxruntime numpy pillow torch huggingface_hub`を実行し、続けて`python inference/run_onnx.py photos/ --refine --out out/`を実行する。`--refine`は単一推論後に小型refinerを適用する作者推奨設定。`--enhanced`は鏡像と±4度回転を含む6回推論の後処理。以下は作者の説明であり独立検証ではない。

## 変更履歴

- 2026-12-18: 初回登録
