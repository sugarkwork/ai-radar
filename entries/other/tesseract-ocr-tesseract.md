---
name: "Tesseract OCR"
genre: "other"
url: "https://github.com/tesseract-ocr/tesseract"
flags: ["unverified"]
risk_notes: "日本語の対応条件は添付READMEに明記されていない。依存関係の記述は添付末尾で途切れており、完全な依存一覧は不明。"
repo: "tesseract-ocr/tesseract"
stars: 78081
forks: 10971
open_issues: 511
size_kb: 56604
language: "C++"
created: "2014-08-12"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:06:24.287023+00:00"
---

# Tesseract OCR

## 出来ること

- 画像から文字を認識するOCRエンジン。PNG、JPEG、TIFFなどを入力でき、プレーンテキスト、hOCR、PDF、不可視テキストのみのPDF、TSV、ALTO、PAGEを出力できる。C/C++ APIから独自アプリケーションにも組み込める。

## 目的・背景

- Tesseract 4は行認識に重点を置いたLSTMベースのOCRを導入し、旧来の文字パターン認識エンジンもサポートする。READMEではUTF-8と100を超える言語の認識に対応すると説明されている。認識結果の改善には入力画像の品質改善が必要になる場合がある。

## 依存関係

- Leptonicaを使用する。旧エンジンとの互換動作には旧エンジン対応のtraineddataが必要。依存パッケージには本体と異なるライセンスが適用される場合がある。

## 実行条件

- CLIのtesseractまたはライブラリのlibtesseractを使用する。公式プロジェクトにはGUIを含まない。事前ビルド済みパッケージの導入またはソースビルドを選択できる。ソースビルドでは対応コンパイラを確認する。コードはApache License 2.0。

対応言語: READMEによるとOCRは100を超える言語を認識できる。個別言語と学習データの対応条件は添付READMEだけでは特定できない。（出典: https://github.com/tesseract-ocr/tesseract）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Tesseractをインストールし、入力画像を用意する。CLIで `tesseract imagename outputbase [-l lang]` を実行する。必要に応じて `--oem` と `--psm` を指定する。オプションは `tesseract --help` で確認できる。

## 変更履歴

- 2026-12-25: 初回登録
