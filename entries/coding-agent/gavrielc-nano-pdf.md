---
name: "Nano PDF Editor"
genre: "coding-agent"
url: "https://github.com/gavrielc/Nano-PDF"
repo: "gavrielc/Nano-PDF"
license: "MIT"
stars: 1335
language: "Python"
created: "2025-11-28"
updated: "2025-12-03"
forks: 87
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8509
archived: false
flags: ["unverified"]
risk_notes: "Gemini APIキーには課金有効化が必要とREADMEに記載されています。画像生成の結果やOCRの精度は独立検証していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131662840637341999"]
fetched_at: "2026-12-27T12:36:26.351814+00:00"
---

# Nano PDF Editor

## 出来ること

- 自然言語の指示でPDFスライドの既存ページを編集し、新しいスライドを追加するCLIです。READMEによると、Gemini 3 Pro Imageでページ画像を生成し、Tesseract OCRで検索可能なテキスト層を復元してPDFへ差し替えます。複数ページの並列処理、スタイル参照ページ、出力解像度の指定に対応すると説明されています。

## 目的・背景

- PDFの見た目を指示に沿って変更しつつ、検索可能なテキスト層を保持することを目的としたツールです。

## 依存関係

- README記載: Python 3.10以上、Poppler（PDFレンダリング）、Tesseract（OCR）。Gemini 3 Pro Imageを使うため、課金を有効にしたGoogle Gemini APIキーも必要です。

## 実行条件

- READMEではpipまたはuvxでの導入を案内しています。ソースからはuv syncまたはpip install -e .で導入し、GEMINI_API_KEYを設定して実行します。PopplerとTesseractのインストール手順はmacOS、Windows、Ubuntu/Debian向けに掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install nano-pdf` で導入します。
2. 課金有効化済みのGemini APIキーを `GEMINI_API_KEY` に設定します。
3. `nano-pdf edit my_deck.pdf 2 "Change the title to 'Q3 Results'"` の形式で対象PDF、ページ番号、編集指示を渡します。
4. 新規ページは `nano-pdf add my_deck.pdf 0 "Title slide with 'Q3 2025 Review'"` の形式で追加します。

## 変更履歴

- 2026-12-27: 初回登録
