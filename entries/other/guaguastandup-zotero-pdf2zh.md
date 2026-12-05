---
name: "Zotero PDF2zh"
genre: "other"
url: "https://github.com/guaguastandup/zotero-pdf2zh"
repo: "guaguastandup/zotero-pdf2zh"
license: "AGPL-3.0"
stars: 8582
language: "Python"
created: "2025-01-14"
updated: "2026-11-25"
forks: 311
open_issues: 61
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 160202
archived: false
flags: ["unverified"]
risk_notes: "READMEは2026年8月19日付で全面的な再構築中とし、現行版の質問対応が遅れる可能性を告知しています。翻訳品質や記載機能の実機検証は行っていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2120008044272890293"]
fetched_at: "2026-11-27T01:15:44.753927+00:00"
---

# Zotero PDF2zh

> 出典の確認日時: 2026-11-27 01:14 UTC ～ 2026-11-27 01:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Zotero内でPDF2zh / PDF2zh_nextを使ったPDF翻訳を行うプラグインとPythonサーバーです。READMEでは数式とレイアウトを保った翻訳、原文と訳文の二言語表示、範囲を指定した閲覧、複数PDFの一括翻訳、複数のLLMサービス設定が案内されています。翻訳エンジンとしてpdf2zh/pdf2zh_nextを切り替えられ、Wenyiエンジンも選択肢として記載されています。

## 目的・背景

- ZoteroからPDF翻訳エンジンを利用できるようにするプロジェクトです。README記載の翻訳環境のテスト基準はpdf2zh_next 2.10.2、BabelDOC 0.7.1、PyMuPDF 1.28.2です。これは作者が示す環境情報で、独立した動作検証ではありません。

## 依存関係

- READMEではPython 3.12を推奨し、サーバー環境の管理にuvまたはcondaを使う手順が説明されています。翻訳にはPythonサーバーを起動したままにする必要があります。翻訳エンジンの基準バージョンはpdf2zh_next 2.10.2、BabelDOC 0.7.1、PyMuPDF 1.28.2と記載されています。

## 実行条件

- README記載の手順では、Zotero 7〜11とPython 3.12を用意し、uvまたはcondaでサーバーをセットアップして起動した後、XPIプラグインをZoteroにインストールします。既定のサーバー待受先は127.0.0.1、ポートは8890です。uv利用時はサーバーフォルダーを移動・改名しないよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEには日本語利用者向けの説明・手順と日本語READMEへのリンクがあるが、翻訳機能の入力・出力として日本語をサポートするかは提示された一次資料では確認できない。（出典: https://github.com/guaguastandup/zotero-pdf2zh）

## 最短手順

- READMEの案内に従い、uvまたはcondaを用意し、リリースのserver.zipを展開してserverディレクトリでサーバーを起動します。次にリリースのXPIをZoteroの「ツール-プラグイン」からインストールし、プラグイン設定でサーバー接続を確認して翻訳エンジンやサービス設定を行います。READMEはuvの場合の起動例として `uv run --python 3.12 --with-requirements requirements.txt server.py` を示しています。

## 変更履歴

- 2026-12-05: 初回登録
