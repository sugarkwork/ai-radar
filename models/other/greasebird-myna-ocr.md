---
name: "Myna OCR"
genre: "other"
url: "https://huggingface.co/greasebird/myna-ocr"
model: "greasebird/myna-ocr"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカード本文は取得できず、公式GitHub READMEで照合した。ベンチマークは開発者による測定。旧スキャンの精度には課題があると作者が報告している。"
downloads: 767
likes: 26
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2133901844892262412"]
fetched_at: "2026-12-23T12:13:16Z"
---

# Myna OCR

## 出来ること

- PDFの既存テキスト層と画像領域のOCRを組み合わせ、読み順付きHTML、座標付きJSON、検索可能なPDFを出力する。表はHTML、数式はLaTeXとして取り出す設計。

## 目的・背景

- CPU中心の文書解析向け。公式READMEによると21個の小型ONNXネットワークを使用する。開発者報告のOmniParseBench 1.10.11全2,937ページで83.0、比較対象のIndra OCR 1.2.0は78.2、OCRia-nano 1.5.0は78.3。

## 収録ファイル

- 公式READMEでは配布先のモデル群としてdet.onnx、router.onnx、rec_topk*.onnx、wordgraph_mt.onnx、tab.onnx、mathenc.onnx、mathdec.onnxなどを案内している。

## 実行条件

- Python 3.10以上。ONNX Runtime、NumPy、OpenCV、pypdfium2などを使用。GPU不要。並列処理にはプロセスを使用し、Converterをプロセスごとに作成する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEに従い、pip install myna-ocr と pip install huggingface_hub を実行後、hf download greasebird/myna-ocr --local-dir models/ で重みを取得する。myna-ocr paper.pdf scan.png --models models/ --out out/ で変換する。

## 変更履歴

- 2026-12-23: 初回登録
