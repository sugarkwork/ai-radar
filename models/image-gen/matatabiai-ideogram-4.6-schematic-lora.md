---
name: "Ideogram 4.6 Schematic LoRA"
genre: "image-gen"
url: "https://huggingface.co/MatatabiAI/ideogram-4.6-schematic-lora"
model: "MatatabiAI/ideogram-4.6-schematic-lora"
license: "other"
downloads: 55
likes: 13
created: "2026-12-26"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "ライセンスはIdeogram 4.6と同じ非商用モデル契約。RTX 4090での処理時間と解像度別の品質は作者の記載で、独立した実測ではない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2137322140856947039"]
fetched_at: "2026-12-28T06:19:54Z"
---

# Ideogram 4.6 Schematic LoRA

## 出来ること

- Ideogram 4.6向けのLoRA群。入力画像から相対深度、表面法線、Albedo、全身・手・顔のPose、指定対象のSegmentation、隠れた部分を含むAmodal Segmentationを画像として生成する。SegmentationとAmodal Segmentationは同じLoRAファイルを使う。モデルカードは最先端性能ではないと述べ、各タスクの比較・ベンチマークと制約も記載している。

## 目的・背景

- Vision Bananaの「画像生成モデルにコンピュータビジョンの回答を画像として描かせる」発想から着想したと作者が説明。各タスクを約1,000〜4,400組のペアで学習したと記載している。

## 収録ファイル

- モデルカードには5つのLoRAと各タスク用ComfyUIワークフローが掲載されている。深度・法線・Albedo・Pose・Segmentation・Amodal Segmentationのファイル名と配置案内はモデルカード参照。

## 実行条件

- ComfyUIを更新し、対象タスクのワークフローを開いて画像を読み込み実行する。カスタムノード不要。ベースモデルの利用前にHugging Faceでライセンスへの同意が必要。作者の案内ではLoRAは一度に1つ、strength 1.0、12 steps。入力は深度・法線・Segmentation・Amodal Segmentationで最大8メガピクセル、Albedoで最大4メガピクセルを目安とし、それより大きい画像は縮小する。Poseは約1メガピクセルが最適とされる。作者はRTX 4090で1メガピクセル約6秒、4メガピクセル約40秒、8メガピクセル約2〜5分と報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- タスクに合うワークフローを開き、画像を読み込んで実行する。ワークフロー内の指示文はそのまま使い、Segmentationでは対象名だけを変更する。Amodal Segmentationも専用の指示文を使い、対象名を置き換える。深度は相対値で実距離ではない。作者は、Albedoで強い影が残る場合や細部が変わる場合、Poseで左右の取り違え等、Segmentationで隣接物体も選択する場合などの制約を記載している。

## 変更履歴

- 2026-12-28: 初回登録
