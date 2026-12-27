---
name: "Ostris Caption Grounding 2B"
genre: "image-gen"
url: "https://huggingface.co/ostris/caption_grounding_2B"
model: "ostris/caption_grounding_2B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "座標精度や各環境での実用性は独立に確認していない。RTX 5090での処理速度・VRAM使用量は作者による記載で、独立実測ではない。"
downloads: 360
likes: 13
created: "2026-12-08"
updated: "2026-12-08"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131557656754049288"]
fetched_at: "2026-12-27T13:50:45Z"
---

# Ostris Caption Grounding 2B

## 出来ること

- 画像とキャプションを受け取り、キャプション中の語句に対応する領域を矩形で示す。出力は語句の開始・終了位置と、画像の幅・高さをそれぞれ0〜1000とする左上・右下座標。複数対象の語句には同じ行に複数の矩形を出力する。

## 目的・背景

- 作者は、画像データセットのキャプションに対象物のボックスを追加するための、Qwen/Qwen3.5-2Bのファインチューニングモデルと説明している。

## 収録ファイル

- モデルカードによると、全体のモデルを含むbf16形式の単一Safetensorsファイルを収録。設定、トークナイザー、チャットテンプレートはベースモデルのもの。

## 実行条件

- モデルカードはQwen3.5をサポートするTransformersのバージョンが必要と記載。画像は最大1024×1024ピクセル相当の面積で処理し、それより大きい画像はリポジトリ内のプロセッサが縮小すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- キャプションを空白で分割し、各語の前に0始まりの位置番号を付けて画像とともに入力する。モデルカードにはTransformersによる実行例と、AI Toolkitのcaption jobでCaption Groundingを選ぶ手順がある。AI Toolkitでは既存キャプションのある画像について、隣に.boxes.txtファイルを作成すると作者が説明している。

## 変更履歴

- 2026-12-27: 初回登録
