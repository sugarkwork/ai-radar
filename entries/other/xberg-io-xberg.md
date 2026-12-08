---
name: "Xberg"
genre: "other"
url: "https://github.com/xberg-io/xberg"
repo: "xberg-io/xberg"
language: "Rust"
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は107文書形式・371プログラミング言語とするが、公式READMEは112文書形式・426コード言語と記載。 投稿文は対応文書形式を107、コード言語を371と記載するが、添付READMEは112形式・426言語としている。READMEの数値を掲載した。機能説明は公式READMEの記載であり、独立した実機検証ではない。添付READMEにはインストールや実行の具体的手順が含まれていない。"
stars: 9672
forks: 630
open_issues: 144
size_kb: 1119903
created: "2025-01-31"
updated: "2026-12-08"
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/dextune/status/2120966107163185358"]
fetched_at: "2026-12-08T10:54:16.716952+00:00"
---

# Xberg

## 出来ること

- 公式READMEは、PDFやOffice文書、画像、HTML、メール、電子書籍、科学出版物、構造化データなど112形式（146拡張子）の抽出、OCR、音声・動画の文字起こし、アーカイブの再帰的な展開、426プログラミング言語のコード構造抽出、埋め込み生成などを機能として挙げている。出力形式はプレーンテキスト、Markdown、Djot、HTML、JSON tree、Docling DocTags。これらはREADMEに記載された機能であり、独立実測結果ではない。

## 目的・背景

- READMEは、形式判定・読み取り・抽出を一つのエンジンにまとめ、複数ライブラリを組み合わせずに文書から構造化コンテンツを得る用途を説明している。

## 依存関係

- READMEによると、URL取り込みにはurl-ingestion機能、音声・動画の文字起こしにはtranscription機能が必要。文字起こしはWhisper ONNX、OCRはTesseract・PaddleOCR・Candle・VLMなどのバックエンドが記載されている。個別機能の追加依存関係は添付READMEの範囲では確認できない。

## 実行条件

- READMEはRust、Python、Node.js、Go、Java、C#、Ruby、PHP、Elixir、Dart、Swift、Zig、WASM、Kotlin、C FFIから呼び出せるとし、ライブラリ、CLI、REST API、MCPサーバーとしての実行形態を挙げる。CPUで動作し、GPUは不要との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの範囲にはインストールや実行の手順は記載されていない。

## 変更履歴

- 2026-12-08: 初回登録
