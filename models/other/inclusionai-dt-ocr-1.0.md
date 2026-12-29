---
name: "DT-OCR-1.0"
genre: "other"
url: "https://huggingface.co/inclusionAI/DT-OCR-1.0"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "日本語OCRの対応状況は公式資料で確認できない。"
model: "inclusionAI/DT-OCR-1.0"
downloads: 0
likes: 20
created: "2026-12-28"
updated: "2026-12-28"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rS_alonewolf/status/2137726546651591163"]
fetched_at: "2026-12-29T11:13:54Z"
---

# DT-OCR-1.0

## 出来ること

- 切り出した画像から印刷文字、表、数式を認識するOCRモデル。表はOTSL、数式はLaTeXとして出力する。別途提供されるレイアウト解析モデルとパイプラインを組み合わせると、複数ページのPDFや画像を解析し、Markdownと構造化JSONを出力できる。文字の欠落、数式の誤読、読み順の誤りがあり得るため、重要な内容は原文と照合する。

## 目的・背景

- Ant Digital TechnologiesがQwen3.5を基に調整した、文書認識向けの軽量モデル。公式資料は認識モデルを0.8Bパラメータと説明している。

## 収録ファイル

- Hugging Faceの配布には、Safetensors形式の重み、設定、トークナイザー、プロセッサー設定、チャットテンプレート、README、LICENSEが含まれる。モデル本体はApache-2.0で、外部依存物にはそれぞれのライセンスが適用される。

## 実行条件

- 切り出し領域の推論例はtransformers 5.9.0、torch 2.10.0、torchvision 0.25.0、Pillow 10.4以上で検証されたと記載され、CPUまたはCUDAを選択する。ページ全体の公式パイプラインは別途PP-DocLayoutV4とvLLMを利用する。公式リポジトリのクイックスタートはLinux x86_64、Python 3.10、CUDA 12.8互換ドライバーを備えたNVIDIA GPUを指定する。

対応言語: 公式資料はページ全体の文書解析で中国語と英語の混在に対応すると説明している。他の言語の対応範囲は不明。（出典: https://github.com/ant-research/DT-OCR）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのtransformers例で依存ライブラリを導入し、モデルとプロセッサーを読み込み、画像を用意してtext・table・formulaに対応するプロンプトを選んで推論する。ページ全体を処理する場合は公式GitHubのdtocrを導入し、レイアウトモデルとvLLMサーバーを設定したうえで `dtocr parse document.pdf -o output --visualize` を実行する。

## 変更履歴

- 2026-12-29: 初回登録
