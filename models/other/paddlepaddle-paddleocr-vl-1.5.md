---
name: "PaddleOCR-VL-1.5"
genre: "other"
url: "https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.5"
model: "PaddlePaddle/PaddleOCR-VL-1.5"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "公式モデルカードでは契約書・請求書を個別の対応対象として明記していない。投稿に記載された社内サーバー向けの実行構成・性能条件も、このモデルカードでは確認できない。"
downloads: 32774
likes: 629
created: "2026-01-28"
updated: "2026-12-08"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:37:53.947647+00:00"
---

# PaddleOCR-VL-1.5

## 出来ること

- 公式モデルカードは、画像化された文書の解析に加え、文字・表・数式・チャートの認識、文字領域の検出と認識、印章認識を機能として挙げている。ページをまたぐ表の結合にも対応すると説明している。投稿は契約書・請求書・表の認識用途を紹介しているが、契約書・請求書の個別対応はモデルカードで確認できない。

## 目的・背景

- 文書解析を目的とする0.9B規模の視覚言語モデルとして公開されている。モデルカードには、スキャン、傾き、湾曲、画面撮影、照明の違いを含む評価について作者側の報告が掲載されている。記載されたベンチマーク結果はモデルカード上の報告であり、ここで独立に再測定したものではない。

## 収録ファイル

- Hugging Faceのモデルページでモデルファイルを配布。モデルカードにはSafetensors、BF16との表示がある。

## 実行条件

- 公式モデルカードの基本手順はPaddlePaddleとPaddleOCRを導入し、PaddleOCRのCLIまたはPython APIでモデル版v1.5を指定するもの。CUDA 12.6向けのPaddlePaddle GPU導入例が記載され、他のCUDA版とCPU版は別のインストール案内を参照するよう案内されている。Transformers経由の例にはTransformers 5以上、PyTorch、Pillowが登場する。必要メモリや投稿のPC構成での動作はモデルカードから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- PaddleOCRを導入後、Pythonでは `from paddleocr import PaddleOCRVL`、`pipeline = PaddleOCRVL(pipeline_version="v1.5")` として初期化し、`pipeline.predict("path/to/document_image.png")` で文書画像を処理する。結果はJSONまたはMarkdown形式で保存できる。公式モデルカードは、Transformersの例は要素単位の認識と文字領域認識に限られ、ページ単位の文書解析には公式方式を推奨すると記載している。

## 変更履歴

- 2026-12-27: 初回登録
