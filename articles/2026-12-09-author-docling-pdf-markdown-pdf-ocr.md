---
name: "Doclingの使い方と実測｜日本語の注文書PDFを表ごとMarkdownにする実装と、スキャンPDFでOCRに回ったときの結果"
genre: "article"
url: "https://exbridge.jp/vibeblog/2026-12-09-docling-nihongo-pdf-hyo-jissoku.html"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "一致率・処理時間は著者が示した各1ページの見本と特定環境での報告で、独立検証ではありません。複数ページ、他の書式、Tesseract 5系、GPU等での結果は記事でも未確認です。記事のコードはDocling 2.132.0を対象にしています。現行公式例では全ページOCRを mode=OcrMode.FULL_PAGE と記載しています。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xb_bittensor/status/2131123396457218342"]
fetched_at: "2026-12-28T02:13:00.602776+00:00"
---

# Doclingの使い方と実測｜日本語の注文書PDFを表ごとMarkdownにする実装と、スキャンPDFでOCRに回ったときの結果

## テーマ

- Doclingを使い、日本語の注文書PDFを表構造を保ってMarkdownへ変換する実装例と、文字層のあるPDF・スキャンPDF・画像でのOCR挙動を扱う記事。

## 著者の主張

- 著者はDocling 2.132.0、Tesseract 4.1.1（jpn＋eng）、Python 3.10.12等の環境で、CPUを使った実装例を示しています。`PdfPipelineOptions`でOCRと表構造抽出を有効にし、`TesseractCliOcrOptions(lang=['jpn', 'eng'])`を設定、`DocumentConverter`で変換して`export_to_markdown()`する手順、表のMarkdownから列数等を使って明細を抽出する規則、日本語間の空白を除く後処理が記載されています。著者の報告では、1ページの文字層付き見本は36項目中36項目一致、スキャンPDFは2項目一致、画像2点は0項目一致。CPU 16コア環境で、同一プロセスの2回目以降は文字層付きPDFが約4.0〜4.2秒、スキャンPDFが約6.0〜6.2秒でした。これらは記事著者による計測報告です。

## 裏取り・注意点

- Docling公式の全ページOCR例でも、Tesseract CLIと表構造抽出を設定し、`mode=OcrMode.FULL_PAGE`で変換してMarkdown出力する手順を確認できます。記事の説明どおり、現行公式例の全ページOCR指定は`mode`です。記事の一致率や速度を独立に再測定したものではなく、著者も見本各1ページに限るとしています。複数ページ、複雑な表、別OCRエンジンやTesseract 5系、GPUでの結果は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（著者・株式会社エクスブリッジ）: https://exbridge.jp/vibeblog/2026-12-09-docling-nihongo-pdf-hyo-jissoku.html
Docling公式「Force full page OCR」: https://docling-project.github.io/docling/_generated/examples/full_page_ocr/

## 変更履歴

- 2026-12-28: 初回登録
