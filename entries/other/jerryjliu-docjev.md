---
name: "DocJev"
genre: "other"
url: "https://github.com/jerryjliu/docjev"
repo: "jerryjliu/docjev"
license: "Apache-2.0"
stars: 570
language: "Python"
created: "2026-09-19"
updated: "2026-09-26"
forks: 40
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55969
archived: false
flags: ["unverified"]
risk_notes: "README記載の精度パイロット結果はプロジェクト側の報告であり、独立した実測としては確認していない。添付READMEはPython API節の途中で終わっているため、依存関係の全容は不明。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138628996002726078"]
fetched_at: "2026-12-31T17:10:12.425214+00:00"
---

# DocJev

## 出来ること

- PDF・DOCX・PPTXを入力し、自然言語のカテゴリ規則に基づく文書分類、または複数文書を含むファイルの境界検出とページ範囲分割を行うPythonライブラリ、CLI、ローカルアプリ。READMEによると、LiteParseがページ全文をローカル抽出し、Jevがカテゴリまたは文書境界を判定する。分割結果のPDF書き出しは任意。

## 目的・背景

- 複数の文書がまとめられたファイルを、自然言語で指定した規則に沿って分類・分割するための独立したオープンソース実装。READMEは、LlamaIndexのホスト型Classify/Split APIや実装を利用していないと説明している。

## 依存関係

- Jev判定にはTypeSafe APIキーが必要。READMEではLiteParseによるローカルのページ文字抽出を説明している。DOCX・PPTXにはLibreOfficeが必要。LlamaParseのクラウドOCRとベースライン比較用のOpenAI APIキーは任意。

## 実行条件

- Python 3.11以上。READMEのクイックスタートはリポジトリをcloneし、uv syncを実行する手順を掲載。DOCX/PPTXのページ番号はPDFレンダリングに基づき、PPTXは1スライドを1ページとして扱う。初回のスキャンPDF解析では英語OCR言語データをダウンロードする場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneしてdocjevディレクトリへ移動。2. uv syncを実行し、TYPESAFE_API_KEYを設定。3. `uv run docjev classify <PDF> --rules <規則ファイル>` で分類、または `uv run docjev split <PDF> --rules <規則ファイル> --output <結果JSON>` で分割する。READMEには`uv run docjev doctor --smoke`によるスモークチェックも記載されている。

## 変更履歴

- 2026-12-31: 初回登録
