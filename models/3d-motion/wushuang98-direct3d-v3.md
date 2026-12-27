---
name: "Direct3D-V3"
genre: "3d-motion"
url: "https://huggingface.co/wushuang98/Direct3D-V3"
model: "wushuang98/Direct3D-V3"
license: "mit"
downloads: 6995
likes: 254
created: "2026-11-19"
updated: "2026-11-28"
flags: ["unverified"]
risk_notes: "投稿のコマンドはComfy-Org/Direct3D-v3から重みを取得する一方、この候補URLはwushuang98/Direct3D-V3。INT8 1.1重み3種、DINOv3重み、約6.4 GBという投稿記載はComfy-Org側の配布物に関する情報であり、この候補リポジトリの収録ファイルや容量を示すものではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hiwise_aigc/status/2132136624381473016"]
fetched_at: "2026-12-27T00:04:41Z"
---

# Direct3D-V3

## 出来ること

- 公式モデルカードによると、参照画像と粗いメッシュを使い、段階的に3D形状を生成・精細化してGLBとして出力する。作者は、より高解像度の段階を使うと表面の細部を追加できると説明している。

## 目的・背景

- 公式説明では、潜在表現用のVAEを介さず、SDFボクセル格子を直接扱う拡散Transformerとして設計されている。

## 収録ファイル

- 公式リポジトリのモデルカードは、512・1024・1536段階の形状モデル構成を案内している。投稿で挙げられたINT8重みとDINOv3ファイルは別のComfy-Org配布リポジトリにある。

## 実行条件

- 公式デモの記載はLinux、Python 3.12、PyTorch 2.14.1、CUDA 13.0、CUDA 13.0 Toolkit、C++20コンパイラ。GPUメモリ使用量などの実行可否は環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順では、通常は入力画像からVecShapeで粗いメッシュを作り、Direct3D-V3の段階的推論に渡す。既存メッシュを使う場合はOBJ・GLB・PLYを指定でき、その場合VecShapeとQwenの工程を省略できる。推論例は公式READMEを参照。

## 変更履歴

- 2026-12-27: 初回登録
