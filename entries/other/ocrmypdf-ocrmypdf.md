---
name: "OCRmyPDF"
genre: "other"
url: "https://github.com/ocrmypdf/OCRmyPDF"
repo: "ocrmypdf/OCRmyPDF"
license: "MPL-2.0"
stars: 35539
language: "Python"
created: "2013-12-20"
updated: "2026-12-06"
forks: 2491
open_issues: 83
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 72701
archived: false
flags: []
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
risk_notes: ""
sources: ["https://x.com/naka_1717/status/2121175122924986374"]
fetched_at: "2026-12-10T15:23:31.199691+00:00"
---

# OCRmyPDF

## 出来ること

- スキャンPDFにOCRテキスト層を加え、検索やコピー＆ペーストができるPDFを生成する。画像ファイルを1ページPDFに変換する例もREADMEにある。

## 目的・背景

- READMEでは、既存のOCRツールにおける画像とテキストの位置ずれ、多言語文字の扱い、画像解像度の変更、出力サイズ、クラッシュ、PDFの妥当性などの課題を挙げ、開発の動機としている。

## 依存関係

- READMEによると、Pythonに加えてGhostscriptとTesseract OCRのインストールが必要。Tesseractの言語パックも利用言語に応じて必要となる。

## 実行条件

- READMEはLinux、Windows、macOS、FreeBSDをサポート対象として記載し、Dockerイメージも案内している。Tesseract 4.1.1以降が必要。

対応言語: Tesseractの100以上の言語を認識対象としており、実際の対応は利用可能な言語パックに依存する。複数言語を指定できる。（出典: https://github.com/ocrmypdf/OCRmyPDF）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストール後、`ocrmypdf input_scanned.pdf output_searchable.pdf` を実行する。言語を指定する場合は `ocrmypdf -l eng+fra input.pdf output.pdf` のように `-l` を使う。

## 変更履歴

- 2026-12-10: 初回登録
