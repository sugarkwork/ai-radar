---
name: "BEN3 safetensors for ComfyUI"
genre: "image-gen"
url: "https://huggingface.co/StudioYebisu-ship-it/BEN3-safetensors-ComfyUI"
model: "StudioYebisu-ship-it/BEN3-safetensors-ComfyUI"
license: "other"
downloads: 314
likes: 97
created: "2026-12-02"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "独立した動作・精度検証は未実施。FP16のIoU値や投稿者作例の品質は投稿者の報告であり、別途確認していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/studio_yebisu/status/2128035172268535977"]
fetched_at: "2026-12-15T08:04:06.340502+00:00"
---

# BEN3 safetensors for ComfyUI

## 出来ること

- 作者のモデルカードでは、ComfyUI上でBEN3の重みを読み込み、画像バッチや動画フレームを処理し、RGBA前景画像または背景合成画像とMASKを出力できると説明されています。FP32とFP16のsafetensorsを収録し、ノードからの自動ダウンロードにも対応するとしています。

## 目的・背景

- 作者は、公開BEN3モデルのben3.pthをComfyUIで利用しやすいsafetensors形式に変換し、専用ノードを用意したと説明しています。モデルカードによれば、対象は商用融合ネットワークを含まないBEN3の公開multi-hypothesis generatorです。

## 収録ファイル

- モデルカード記載の主なファイルはben3.safetensors（FP32）、ben3_fp16.safetensors（FP16）、config.json、LICENSE、DINOV3_LICENSE.mdです。作者はFP32重みが上流チェックポイントの371テンソルとbit-identicalと記載しています。

## 実行条件

- モデルカードはComfyUI 0.21.0以上を推奨し、配布ノードのREADMEはtransformers 4.56.xと5.xの両対応を記載しています。ComfyUI/models/background_removal/に重みを置くか、ノードのBEN3 Model Loaderから自動取得して読み込みます。同フォルダはComfyUI標準BiRefNetローダーと共有されるため、BEN3重みはBEN3 Model Loaderで選択します。ライセンスはMITに加え、DINOv3由来パラメータに関してDINOv3 Licenseの条件が適用されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードに記載された手順: ComfyUI/custom_nodesへ移動し、git clone https://github.com/yebisu0529-ship-it/ComfyUI-BEN3.git を実行。作成されたComfyUI-BEN3ディレクトリで pip install -r requirements.txt を実行してComfyUIを再起動します。BEN3 Model LoaderでFP16またはFP32の自動取得プリセットを選ぶか、重みをComfyUI/models/background_removal/へ配置しファイル名を選択します。

## 変更履歴

- 2026-12-15: 初回登録
