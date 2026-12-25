---
name: "Godot Engine documentation"
genre: "other"
url: "https://github.com/godotengine/godot-docs"
flags: ["unverified"]
risk_notes: "元投稿は2Dゲームの一般的な制作原理を説明しており、READMEには個別のSpriteや状態機械の実装手順は記載されていない。HTMLの再ビルドに必要な依存パッケージの版や実行コマンドはREADMEだけでは不明。 GitHub APIでライセンスを確認できていません。"
repo: "godotengine/godot-docs"
stars: 6010
forks: 3861
open_issues: 1127
size_kb: 670389
language: "reStructuredText"
created: "2015-12-12"
updated: "2026-12-24"
archived: false
license: "unknown"
commits_30d: 43
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Maxdkhye/status/2133476445485977726"]
fetched_at: "2026-12-25T06:20:49.109388+00:00"
---

# Godot Engine documentation

## 出来ること

- Godot Engineの公式ドキュメントのreStructuredTextソースを参照・編集できる。stable、latest、3.6のHTMLおよびePubを取得してオフラインで閲覧できる。

## 目的・背景

- SphinxでGodot公式サイト向けのHTMLドキュメントを生成するためのリポジトリ。マニュアル、クラスリファレンス、翻訳などへの貢献手順も案内している。classes/以外はCC BY 3.0、classes/はMITライセンスとREADMEに記載されている。

## 依存関係

- HTML生成にはSphinxを使用する。表示テーマはカスタマイズされた sphinx_rtd_theme。具体的な依存パッケージのバージョンはREADMEに記載されていない。

## 実行条件

- オフラインHTMLはWebブラウザー、ePubは電子書籍リーダーアプリで閲覧する。OSやGodot実行環境の要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDownload for offline useからstable、latest、3.6のいずれかのHTML版ZIPを取得する。展開後、最上位のindex.htmlをブラウザーで開く。ePub版はZIP展開後にGodotEngine.epubをリーダーで開く。

## 変更履歴

- 2026-12-25: 初回登録
