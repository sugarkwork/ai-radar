---
name: "Translate Books with LLMs (TBL)"
genre: "other"
url: "https://github.com/hydropix/TranslateBooksWithLLMs"
repo: "hydropix/TranslateBooksWithLLMs"
license: "AGPL-3.0"
stars: 2806
language: "Python"
created: "2025-05-22"
updated: "2026-12-24"
forks: 380
open_issues: 10
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 199163
archived: false
flags: ["unverified"]
risk_notes: "READMEの「サイズ制限なし」「完全な保持」などは作者の説明で、独立した性能・品質検証は確認していない。PDFは元ページレイアウトを保持せず、スキャンPDFは非対応。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2131891094753628209"]
fetched_at: "2026-12-27T06:49:06.556005+00:00"
---

# Translate Books with LLMs (TBL)

## 出来ること

- 書籍、字幕、文書をAIで翻訳するデスクトップアプリ。README記載の形式はEPUB、SRT、DOCX、PDF、TXT、Markdown、PGN、FB2。Ollamaなどのローカル実行先と複数のクラウドプロバイダーに対応すると説明されている。

## 目的・背景

- 書籍や文書を翻訳する際のファイル構造・書式の扱い、長文の分割、翻訳の途中再開を支援することを目的とする。書式保持や出力品質に関する効果はREADME上の作者説明で、独立検証は確認していない。

## 依存関係

- 配布版はWindowsおよびmacOS向けアーカイブが案内されている。ソースからの起動ではPython 3.11〜3.14、Git、Ollamaが前提として記載されている。クラウドプロバイダー利用時は各プロバイダーのAPIキーを設定する。

## 実行条件

- README記載のソース起動手順は、リポジトリを取得してディレクトリへ移動し、例として `ollama pull qwen3:14b` を実行後、Windowsでは `start.bat`、Mac/Linuxでは `chmod +x start.sh && ./start.sh` を実行する。初回に翻訳プロバイダーを選択する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、利用環境向けリリースを取得して展開し、Windowsで `TranslateBook.exe`、macOSで `./TranslateBook` を起動する。初回にローカルOllamaまたはクラウドAPIキーを使うプロバイダーを選ぶ。

## 変更履歴

- 2026-12-27: 初回登録
