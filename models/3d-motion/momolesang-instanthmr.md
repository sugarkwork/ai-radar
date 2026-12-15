---
name: "InstantHMR"
genre: "3d-motion"
url: "https://huggingface.co/momolesang/InstantHMR"
model: "momolesang/InstantHMR"
license: "other"
downloads: 0
likes: 22
created: "2026-04-29"
updated: "2026-11-10"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2119971060745752998"]
fetched_at: "2026-12-15T08:34:56Z"
---

# InstantHMR

## 出来ること

- 単一画像から人物の3D姿勢・形状を推定し、70個の2D/3DキーポイントやMHRパラメータを出力するモデル。モデルカードはONNXグラフがMHRパラメータ等を返し、別のmhr-body.onnxが70個の3Dキーポイントと18,439頂点のメッシュを生成すると説明している。

## 目的・背景

- スマートフォンなどの端末で動かすことを目指した、画像からのリアルタイム人体メッシュ復元モデル。モデルカードの性能表にはGalaxy S23 NPUでの推論時間が掲載されているが、これは作者側の記載であり、独立した実測ではない。

## 収録ファイル

- Hugging Faceの現行モデルカードには複数サイズのONNXモデル、共有MHRボディグラフ、およびファインチューニング用PyTorchチェックポイントが案内されている。各モデルの利用条件はモデルカードのライセンス表を確認すること。公式GitHub READMEではコードはApache-2.0、モデル重みはSAM Licenseと区別している。

## 実行条件

- モデルカード記載の簡易推論ではPythonからonnxruntime、OpenCV、NumPyを使う。公式デモはGitHubリポジトリのrequirements.txtをインストールして実行する構成で、CPU・CUDA・TensorRTなどの実行プロバイダーに対応するとモデルカードに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのデモ手順：`git clone https://github.com/Naturalpad-studio/InstantHMR.git && cd InstantHMR`、`pip install -r requirements.txt`、`python demo.py --image photo.jpg --model medium`。動画例は`python demo.py --video clip.mp4 --model small --fit 1 --pose-filter one-euro`。モデルカードはデモが必要なファイルをリポジトリからダウンロードすると説明している。

## 変更履歴

- 2026-12-15: 初回登録
