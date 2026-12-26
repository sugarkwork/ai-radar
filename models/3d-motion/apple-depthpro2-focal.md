---
name: "Apple Depth Pro 2 Focal"
genre: "3d-motion"
url: "https://huggingface.co/apple/DepthPro2-focal"
model: "apple/DepthPro2-focal"
license: "other"
flags: ["unverified"]
risk_notes: "重みの利用はApple Machine Learning Research Model licenseに基づく非商用の科学研究・学術開発に限定される。単体利用例は焦点距離の推定までで、深度推定にはDepthPro2本体のモデルも必要。"
downloads: 2157
likes: 26
created: "2026-11-19"
updated: "2026-11-20"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2123780820649578589"]
fetched_at: "2026-12-26T02:20:46.263027+00:00"
---

# Apple Depth Pro 2 Focal

## 出来ること

- 写真、または動画クリップのフレームから焦点距離を推定する23.5Mパラメータのモデル。Depth Pro 2の各サイズと組み合わせる用途も示されている。

## 目的・背景

- 入力画像の焦点距離が不明な場合に推定値を用意するためのモデル。Depth Pro 2では、焦点距離が不明な画像・動画に対して深度推定を行う際に利用できる。機能説明は公開元の記述に基づく。

## 収録ファイル

- モデルリポジトリにはmodel.safetensors、config.json、README.md、LICENSEが掲載されている。モデルカードは重みを約94 MBとしている。

## 実行条件

- Apple公式READMEの実行案内はLinuxまたはApple silicon Macを対象とし、NVIDIA GPU（CUDA）、Apple silicon GPU（MPS）、CPUで実行できるとしている。公式モデルカードの例はPyTorch、huggingface_hub、safetensorsを使い、GPUへモデルを移して実行する。GPU・CPUごとの必要メモリや、この焦点推定重み単体の全環境での動作は資料に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では、Apple公式のml-depth-pro-2をインストールし、huggingface_hubでapple/DepthPro2-focalのmodel.safetensorsを取得、FOVEstimatorへ重みを読み込ませてeval()にする。画像をto_normalized_tensorで変換してfocal_length_pxを呼び出すと、焦点距離をピクセル単位で得る。Depth Pro 2本体と組み合わせる場合は、DepthPro2のfovへFOVEstimatorを設定する例も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
