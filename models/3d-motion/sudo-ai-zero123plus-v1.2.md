---
name: "Zero123++ v1.2"
genre: "3d-motion"
url: "https://huggingface.co/sudo-ai/zero123plus-v1.2"
license: "CC BY-NC 4.0"
model: "sudo-ai/zero123plus-v1.2"
downloads: 14607
likes: 27
created: "2023-12-11"
updated: "2024-02-01"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133940368333058538"]
fetched_at: "2026-12-23T10:01:00Z"
---

# Zero123++ v1.2

## 出来ること

- 単一画像から固定カメラ配置の6視点画像を生成する。方位角は入力視点を基準に30、90、150、210、270、330度。v1.2の仰角は20度と−10度を交互に使用し、画角は30度。3D再構成の入力として利用できる。

## 目的・背景

- 作者は事前学習済み画像拡散モデルを利用して視点間の整合性を持つ画像生成を目指している。v1.2では入力の画角や切り抜きへの対応を改善し、物体サイズを正規化した視点群を出力すると説明している。法線生成用ControlNetは別配布。深度条件付きControlNetの掲載例はv1.1用。

## 収録ファイル

- 配布先にはUNet、VAE、スケジューラ、テキスト・画像エンコーダーなどのDiffusers用構成がある。コードはApache 2.0、モデル重みはCC BY-NC 4.0。作者は商用製品のパイプラインでのモデル利用を制限している。

## 実行条件

- 公式READMEはPyTorch 2.0以上、Diffusers 0.20.2を推奨し、Transformersを使用。CUDAの例を掲載。正方形の入力を要求し、320×320以上を推奨。約5GB VRAMという記載はREADMEのv1.1実行例に対するもので、v1.2の実測値は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのDiffusers手順に従い、カスタムパイプラインsudo-ai/zero123plus-pipelineを指定する。v1.2ではモデルIDにsudo-ai/zero123plus-v1.2を指定し、スケジューラをEulerAncestralDiscreteSchedulerのtrailing設定に変更する。正方形の入力画像を渡し、生成結果のimages[0]を保存する。既定の出力は不透明な灰色背景。実機動作は未検証。

## 変更履歴

- 2026-12-23: 初回登録
