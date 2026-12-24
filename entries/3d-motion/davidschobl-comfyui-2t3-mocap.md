---
name: "ComfyUI-2T3-Mocap"
genre: "3d-motion"
url: "https://github.com/DavidSchobl/ComfyUI-2T3-Mocap"
repo: "DavidSchobl/ComfyUI-2T3-Mocap"
license: "MIT"
stars: 3
language: "HTML"
created: "2026-12-06"
updated: "2026-12-06"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 15950
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133804456726720858"]
fetched_at: "2026-12-24T07:10:04.765355+00:00"
---

# ComfyUI-2T3-Mocap

## 出来ること

- ComfyUI内で動画の人物姿勢をフレーム間で処理し、BVHまたはスキニング済みGLBとして出力します。READMEによると、足の接地固定、複数人物の共通床面、手や指の動きの再構成、任意設定でのカメラ移動補正や手持ち物体の追跡に対応します。出力はBlender、Unreal、Unity、Godotで使えると作者は説明しています。これらの品質・効果はREADME内の作者の説明で、独立した実測結果ではありません。

## 目的・背景

- READMEは、フレームごとの姿勢推定を動画全体の処理で補正し、足滑りや奥行きの揺れ、人物ごとの床面のずれ、出力時の腕の動きの欠落を扱うツールとして説明しています。

## 依存関係

- ComfyUI 0.47以降と、ComfyUIに組み込まれたSAM3D Body、SAM3 Video Track、MoGeノードが必要と記載されています。numpyとscipyはComfyUIに含まれるとREADMEにあります。opencv-pythonは移動カメラ設定とデバッグオーバーレイに、ultralyticsは任意のYOLOノードに必要です。

## 実行条件

- READMEでは、SAM 3D Bodyのモデルファイル sam_3d_body_dinov3_bf16.safetensors を models/detection/ に置くことを必須としています。SAM 3.1、RT-DETR、MoGeのモデルは複数人物追跡や推定の改善用として案内されています。処理時間についてREADMEは「数秒」と述べていますが、環境別の測定条件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodes にリポジトリをcloneし、必須モデルを指定フォルダへ配置してComfyUIを再起動します。Templatesブラウザーから2T3 Mocapワークフローを開くか、workflows/2t3_mocap_video.jsonを読み込みます。立ち姿などでは contacts=both_planted、固定カメラで歩行等を扱う場合は contacts=auto がREADMEの推奨設定です。結果はノードのPreviewで確認でき、BlenderではFile → Import → glTFまたはBVHから読み込む手順が記載されています。

## 変更履歴

- 2026-12-24: 初回登録
