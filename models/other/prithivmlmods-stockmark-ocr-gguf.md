---
name: "Stockmark-OCR-GGUF"
genre: "other"
url: "https://huggingface.co/prithivMLmods/Stockmark-OCR-GGUF"
model: "prithivMLmods/Stockmark-OCR-GGUF"
license: "apache-2.0"
downloads: 5947
likes: 1
created: "2026-12-16"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "VRAM別の必要量推算は投稿者による概算で、対象GGUF配布ページや公式Stockmark資料で独立には確認できない。BF16 GGUFのファイルサイズは1.56 GBだが、VRAM必要量を示す公式値ではない。性能値はStockmark公式資料に掲載された評価結果で、当方の独立実測ではない。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136974720771805564"]
fetched_at: "2027-01-02T00:30:29.949432+00:00"
---

# Stockmark-OCR-GGUF

## 出来ること

- 0.8Bパラメータの文書OCRモデル。ページ画像1枚から、文書ブロックの種類、正規化バウンディングボックス、内容、読み順をJSONで出力する。縦書きや段組、見開きの読み順を扱い、表はHTML、数式はLaTeX形式で出力する。

## 目的・背景

- Stockmarkが複雑な日本語文書向けに開発したStockmark-OCRをGGUF化した配布。投稿者は8GB級のローカル環境向け候補として紹介しているが、必要VRAMの推算は投稿者による概算で、公式な動作保証値ではない。

## 収録ファイル

- BF16・F16のモデルGGUF（各1.56 GB）、複数の量子化GGUF、imatrix、画像処理用mmproj GGUF（BF16 207 MB、F16 205 MB、Q8_0 116 MB）。

## 実行条件

- 配布ページはllama.cppのllama serveまたはllama cliによる利用手順を掲載し、WindowsのWinGet導入例も示す。メモリ要件の公式な測定値は配布ページに記載されていない。

対応言語: 日本語文書OCRが主対象。公式モデル資料は日本語の縦書き・横書き文書の評価と仕様を掲載。GGUF配布ページの説明には日本語タグがある。（出典: https://huggingface.co/stockmark/Stockmark-OCR）
日本語対応: 日本語文書のOCRに対応。公式資料は複雑な日本語文書、縦書き・横書き、段組、見開きを対象として説明。（出典: https://huggingface.co/stockmark/Stockmark-OCR）

## 使い方

- 配布ページの例では、llama.cppを導入後、`llama serve -hf prithivMLmods/Stockmark-OCR-GGUF:Q4_K_M`でサーバーを起動するか、`llama cli -hf prithivMLmods/Stockmark-OCR-GGUF:Q4_K_M`でCLI実行する。GGUFと量子化版を選択して利用する。

## 変更履歴

- 2027-01-02: 初回登録
