---
name: "ComfyUI-InstantHMR 用 InstantHMR 重量"
genre: "3d-motion"
url: "https://huggingface.co/jtydhr88/ComfyUI-InstantHMR"
model: "jtydhr88/ComfyUI-InstantHMR"
license: "other"
downloads: 0
likes: 1
created: "2026-11-07"
updated: "2026-11-07"
flags: ["unverified"]
risk_notes: "配布者の説明では、nano/tiny/small/mediumは非商用利用のみ、medium_commercialはSAM Licenseの条件下で商用利用可能。適用範囲は配布者の記述に基づく。Hugging Faceのカードはダウンロード数を追跡していないが、候補データの測定値はdownloads=0。READMEの記載から実機での動作や性能を独立確認したものではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/cutetoxicguy/status/2119935567769346151"]
fetched_at: "2026-12-15T08:06:29Z"
---

# ComfyUI-InstantHMR 用 InstantHMR 重量

## 出来ること

- 配布者の説明では、画像・動画中の人物についてポーズ、体形、2D/3Dの70キーポイント、MHRボディメッシュを推定するComfyUI向け重み。ノードREADMEでは、出力をComfyUI標準のSAM 3D Body系ノードで平滑化・描画・アニメーション書き出しに利用できるとしている。これらは配布者・ノード作者の説明であり、独立した動作確認ではない。

## 目的・背景

- InstantHMRをComfyUI-InstantHMRノードパックで使えるよう、ネットワークと対応するMHRボディリグを単一のsafetensorsファイルにまとめた配布物。配布者は、標準SAM 3D Bodyノードと同じMHR形式の出力を目的として説明している。

## 収録ファイル

- nano、tiny、small、medium、medium_commercialの5種類。モデルカード記載のパラメータ数は20.0M〜32.2M、3DPW PA-MPJPEは46.6〜40.0mm（medium_commercialは50.7mm）。これらの評価値は配布者記載で、実測値として独立検証していない。全重みはSAM Licenseとされ、配布者の説明では最初の4種類に非商用制限があり、medium_commercialにはその追加制限がない。

## 実行条件

- ComfyUI-InstantHMRノードパックが必要。重みをComfyUI/models/detectionに置き、Load InstantHMR Modelノードで選択する。人物検出にはRT-DETR Detectのpersonボックス、またはSAM3 Video Trackの追跡結果を利用でき、いずれもない場合はフレーム全体を1人として扱う。body_mesh/bones_only形式のGLBおよびBVH書き出しでは、別途SAM 3D Body loaderからリグ情報を渡す必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. モデルカードから利用するsafetensors重みを選び、ComfyUI/models/detectionに配置する。2. ComfyUI-InstantHMRのLoad InstantHMR Modelノードで重みを選択する。3. Run InstantHMR Predictionに画像・動画と人物ボックスまたはトラックを接続する。ライブ入力はInstantHMR Live Captureでmodel、RT-DETR detector、cameraを選んでStartを押す。端末カメラを使う場合は表示されるQRコードを同一ネットワーク上のスマートフォンで読み取る。いずれも公式README・モデルカードに掲載された手順で、実機での再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
