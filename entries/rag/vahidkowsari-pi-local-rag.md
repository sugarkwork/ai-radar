---
name: "pi-local-rag"
genre: "rag"
url: "https://github.com/vahidkowsari/pi-local-rag"
repo: "vahidkowsari/pi-local-rag"
license: "MIT"
stars: 38
language: "TypeScript"
created: "2026-04-05"
updated: "2026-12-27"
forks: 12
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 654
archived: false
flags: ["unverified"]
risk_notes: "READMEでは埋め込みモデルは初回ダウンロード後にオフラインで動作すると説明されている。OCRはpdftoppmとtesseractが別途必要。README記載の実用効果は独立検証していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138168389990334577"]
fetched_at: "2026-12-31T12:32:25.227467+00:00"
---

# pi-local-rag

## 出来ること

- Piのローカルファイルをインデックス化し、SQLite FTS5のBM25検索とsqlite-vecによるベクトル類似度検索を組み合わせて検索する。関連チャンクの自動注入、手動の検索・再インデックス・更新、インデックス状態の確認を提供する。テキスト、ソースコード、Markdown、JSON、YAMLに加え、PDF、DOCX、HTMLを扱うとREADMEに記載されている。

## 目的・背景

- READMEは、Pi coding agent向けにクラウド依存のないローカルハイブリッドRAGパイプラインを説明している。埋め込みにはXenova/all-MiniLM-L6-v2をTransformers.js経由で使い、初回ダウンロード後はオフラインで動作するとしている。

## 依存関係

- README記載の構成はPi拡張、Transformers.js、SQLite FTS5、sqlite-vec、pdf-parse、mammoth、turndown。スキャンPDFのOCRフォールバックには別途pdftoppm（Poppler）とtesseract、および英語・日本語のtraineddataが必要。

## 実行条件

- READMEにはnpmまたはGit経由のPiへのインストール手順がある。埋め込みモデルは初回利用時に約23 MBをダウンロードし、その後はオフライン実行可能と説明されている。OCRツールが未導入の場合、画像のみのPDFに対するOCRは行われない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install npm:pi-local-rag` を実行する。続けて `/rag index <path>` でファイルまたはディレクトリを索引化し、`/rag search <query>` でハイブリッド検索する。`/rag status` で状態を確認できる。

## 変更履歴

- 2026-12-31: 初回登録
