---
name: "Indra OCR"
genre: "other"
url: "https://github.com/datalab-to/indra"
repo: "datalab-to/indra"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEではコードのライセンスをApache-2.0、モデルのライセンスをOpenRAIL-Mと区別しています。モデルの利用条件の詳細はREADMEの記載だけでは確認できません。"
stars: 2227
forks: 228
open_issues: 14
size_kb: 10911
language: "Python"
created: "2026-10-13"
updated: "2026-12-28"
archived: false
commits_30d: 14
commits_90d: 33
commit_cadence: "weekly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138309966150902141"]
fetched_at: "2026-12-30T22:04:56.022268+00:00"
---

# Indra OCR

## 出来ること

- PDFや画像からMarkdown・テキスト・JSONを出力するOCRパイプラインです。READMEによると、JSONには行やブロックのボックス、ラベル、読み順、信頼度を含められます。手書き、傾いたページ、80以上の言語に対応するとREADMEは説明しています。

## 目的・背景

- CPUで動作する文書OCRを提供し、PDFのテキストレイヤーを利用できるページではそのテキストを読み、必要な箇所をOCRする設計です。精度や対応範囲はREADMEの説明であり、ここでは独立した性能検証を示していません。

## 依存関係

- READMEによると、インストール時にONNX Runtime、OpenCV、pypdfium2を導入し、PyTorchは使用しません。初回実行時にHugging Faceからモデルをダウンロードします。

## 実行条件

- Python 3.10以上。README記載のテスト対象はLinux（x86_64、aarch64）とmacOS（Apple silicon）、Python 3.10〜3.13です。既定モデルは約114 MB。tinyモデルは1 MB未満で、Latin文字の印刷OCR向け、数式認識なし、ONNX Runtime 1.19以上が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: OCRの対応言語として日本語をREADMEに明記。モデル構成や設定ごとの個別条件は引用箇所に記載なし。（出典: https://github.com/datalab-to/indra）

## 最短手順

- READMEのQuickstartにある手順: `pip install indra-ocr` の後、`indra-ocr paper.pdf` でMarkdownを標準出力へ出します。JSON出力は `indra-ocr scan.png --format json`。

## 変更履歴

- 2026-12-30: 初回登録
