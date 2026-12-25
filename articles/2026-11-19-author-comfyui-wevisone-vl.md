---
name: "〖ComfyUI〗WeVisOne-VLの使い方｜テキスト指定で画像セグメンテーション・背景切り抜き"
genre: "article"
url: "https://aiaicreate.com/comfyui-wevisone-vl/"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2123369504147390499"]
fetched_at: "2026-12-25T01:22:28.833893+00:00"
---

# 〖ComfyUI〗WeVisOne-VLの使い方｜テキスト指定で画像セグメンテーション・背景切り抜き

## テーマ

- WeVisOne-VLをComfyUIで使い、画像中の指定対象を切り抜く手順。記事では2B int8の重みをmodels/text_encodersに配置し、Image Segmentation: WeVisOne-VLテンプレートを読み込む。Load Imageで入力画像を選び、WeVisOne-VL Segmentのqueryに対象を入力して実行する。検出、参照表現による位置特定、カウント、OCRなどのtaskも紹介する。

## 著者の主張

- 著者はRTX 4060 Ti（VRAM 16GB、RAM 64GB）で約3秒だったと報告し、実写とイラストで切り抜きを試している。検出精度の評価は試行数が少なく、検出できない画像もあったと追記している。

## 裏取り・注意点

- 公式Comfyワークフローは2B int8のファイル名、segmentationタスク、query、マスク・前景・背景・ボックスの表示を説明している。保存にはSaveImageの追加が必要。記事の速度と検出傾向は著者の報告で、独立実測は未確認。NSFW対象の検出性能に関する比較は確立していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [解説記事](https://aiaicreate.com/comfyui-wevisone-vl/)（2026-11-19）／[Comfy公式ワークフロー](https://comfy.org/hub/workflows/image-segmentation-wevisone-vl/)／[Tencent公式リポジトリ](https://github.com/Tencent/WeVisOne-VL)／[Comfy-Orgモデル配布](https://huggingface.co/Comfy-Org/WeVisOne-VL)

## 変更履歴

- 2026-12-25: 初回登録
