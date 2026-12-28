---
name: "GenSfM"
genre: "3d-motion"
url: "https://huggingface.co/dotblue/GenSfm"
model: "dotblue/GenSfm"
license: "mit"
downloads: 0
likes: 1
created: "2026-10-23"
updated: "2026-10-27"
flags: ["unverified"]
risk_notes: "精度に関する数値は著者らのベンチマーク報告で、独立評価は未確認。隠れた形状は画像から直接復元されず、3D事前分布に基づいて生成される。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125295890164514874"]
fetched_at: "2026-12-28T06:35:34Z"
---

# GenSfM

## 出来ること

- 同一の剛体オブジェクトを写した2〜4枚の未較正画像から、共有3D形状、外観、各画像のカメラ姿勢を推定する。前景マスク付きRGBA画像を入力し、4方向の画像が推奨される。出力としてテクスチャ付きGLBメッシュ、Gaussian表現のPLY、カメラ行列、入力画像と再投影画像を得られる。

## 目的・背景

- GenSfMは、形状とカメラ姿勢を共同生成するネイティブ3D拡散の第1段階と、推定カメラに沿って画像特徴を参照し形状・外観を精細化する第2段階で構成される。著者らはToys4kおよびGoogle Scanned Objectsの4視点評価で、TRELLIS-Mに対する新規視点PSNRの改善、Chamfer距離の低下、5度以内のカメラ姿勢精度を報告している。これらは論文・作者側の報告であり、独立検証結果ではない。

## 収録ファイル

- モデルカードによると、推論用の重み一式を収録し、学習再開用の完全な状態は含まない。配布ページは重みをMIT Licenseとしている。TRELLIS由来のデコーダ・エンコーダには別途元のMIT表記が保持される。DINOv2および任意の背景除去用重みは別依存で、同梱されない。

## 実行条件

- 公式READMEはLinux、NVIDIA GPU、CUDA Toolkit（nvcc）を要求条件として記載し、既定環境をPython 3.12、PyTorch 2.9.1、CUDA 12.8としている。初回実行時に約5.8 GBの事前学習重みとTorch Hub経由のDINOv2画像エンコーダを取得する。背景除去を使う場合はrembgのモデルも初回取得またはキャッシュが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順では、まず公式GenSfMリポジトリのセットアップを行い、前景マスク済みRGBA画像2〜4枚を用意する。`python example_multi_image.py --images 00.png 01.png 02.png 03.png --pretrained dotblue/GenSfm --output-dir outputs/my-object` のように実行する。RGB画像の場合は `--remove-background` を付けられるが、背景が複雑な場合はマスクを確認する。出力GLBはY-up座標で、元のモデル座標からの変換情報は `cameras.json` に含まれる。

## 変更履歴

- 2026-12-28: 初回登録
