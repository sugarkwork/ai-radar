---
name: "AI reads books, page by page"
genre: "rag"
url: "https://github.com/echohive42/AI-reads-books-page-by-page"
repo: "echohive42/AI-reads-books-page-by-page"
license: "MIT"
stars: 3562
language: "Python"
created: "2024-12-28"
updated: "2026-10-30"
forks: 354
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 12182
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述に基づく紹介。実動作の確認範囲はREADME記載のとおりで、OpenAI・Anthropic・Gemini・xAI・OpenRouter APIではライブでの読書実行は未確認。READMEで「テスト済み」とされる内容は作者の報告であり、独立検証ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2132155587563499970"]
fetched_at: "2026-12-26T23:21:44.319833+00:00"
---

# AI reads books, page by page

## 出来ること

- PDF、EPUB、DOCX、Markdown、プレーンテキストをページ単位で処理し、各ページの知識メモにページ番号を付けて保存する。20ページごとに理解内容を振り返り、全ページの処理後にメモと最新の理解内容から本全体の要約を作る。長い本は部分ごとに要約してからまとめる。

## 目的・背景

- READMEでは、本を一度にまとめて処理するのではなく、ページごとに読み、前のページの末尾や蓄積したメモを次のページの処理に使う方式として説明されている。モデルに渡すのは現在のページと読書ツール自身のメモ等で、本のファイル全体やシェル、ツールは渡さないと記載されている。

## 依存関係

- Pythonの仮想環境を作成し、`pip install -r requirements.txt`で依存関係を導入する手順がREADMEにある。PDFはPyMuPDFで読み取り、スキャンページには`--ocr auto`を指定できる。EPUB、DOCX、Markdown、テキストはPython標準ライブラリで直接読むとREADMEに記載。

## 実行条件

- Python 3と、選択したバックエンドの利用環境が必要。Codex CLI、Claude Code、Grok Buildの各プラン用CLI、またはOpenAI、Anthropic、Gemini、xAI、OpenRouterのAPIキーを利用する手順がREADMEに示されている。書籍ファイルはDRMフリーである必要がある。Kindle形式は直接読まず、EPUBへの変換が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`python3 -m venv .venv`、仮想環境の有効化、`pip install -r requirements.txt`を実行する。例として、同梱の`meditations.pdf`を31ページ目から3ページ読むコマンドは`python read_books.py --backend codex --start-page 31 --test-pages 3`。手元の本を読む場合は`python read_books.py path/to/your_book.pdf --backend codex`のように実行する。バックエンドに応じてCLIのログインまたはAPIキー設定が必要。

## 変更履歴

- 2026-12-26: 初回登録
