---
name: "PDF Craft"
genre: "other"
url: "https://github.com/oomol-lab/pdf-craft"
repo: "oomol-lab/pdf-craft"
license: "MIT"
stars: 6962
language: "Python"
created: "2025-02-12"
updated: "2026-12-18"
forks: 515
open_issues: 9
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 83
size_kb: 39096
archived: false
flags: ["unverified"]
risk_notes: "変換結果はスキャン品質、ページレイアウト、OCRモデルに依存するとREADMEに記載。大量処理の前に代表的な文書で確認するよう案内されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2131773822638461286"]
fetched_at: "2026-12-27T08:46:12.180765+00:00"
---

# PDF Craft

## 出来ること

- スキャンPDFを、編集・検索できるMarkdownまたは目次付きEPUBに変換するPythonライブラリ。READMEでは本文、章、目次、脚注、表、数式、画像の認識を説明している。また、PDFやEPUBの翻訳、二言語EPUBの作成、翻訳文の元PDFページへの書き戻しも案内されている。これらはREADMEに記載された機能で、個別環境での動作を独立検証したものではない。

## 目的・背景

- スキャンされた書籍、研究論文、技術文書を、検索・編集や電子書籍リーダーでの閲覧に使える形式へ変換する。READMEには、オンラインサービス、ローカル実行、リモートOCRを使う構成が示されている。

## 依存関係

- Pythonパッケージとして `python -m pip install pdf-craft` で導入する。READMEのクイックスタートはリモートOCRを利用し、PopplerとDeepSeek OCR互換サービスの設定を必要条件としている。ローカルOCRではCUDA、十分なVRAM、モデルファイルが必要とされる。

## 実行条件

- クイックスタートの条件はPython 3.11–3.13、Poppler、動作するDeepSeek OCR互換サービス設定。OCRをリモートで実行する場合はローカルCUDA不要。ローカルOCRはNVIDIA GPUを前提とする構成として説明されている。翻訳や目次解析でリモートLLMを使う場合、該当する内容がそのサービスへ送られるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m pip install pdf-craft` で導入する。2. Python 3.11–3.13、Poppler、DeepSeek OCR互換サービスのURL・APIキー・モデル名を用意する。3. `PDFCraft` と `PDFOptions` にOCR設定を渡し、`craft.convert_pdf_to_markdown("input.pdf", "output.md")` を呼び出す。非同期アプリでは `AsyncPDFCraft` と `await` を使用する。

## 変更履歴

- 2026-12-27: 初回登録
