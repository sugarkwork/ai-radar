---
name: "Anx Reader"
genre: "other"
url: "https://github.com/Anxcye/anx-reader"
repo: "Anxcye/anx-reader"
flags: ["unverified"]
risk_notes: "READMEにAI機能の利用モデル、API設定、料金の記載なし。ライセンスは版による変更が記載されている。"
stars: 9482
forks: 705
open_issues: 101
size_kb: 144764
language: "Dart"
created: "2024-03-28"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 56
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134519916623704568"]
fetched_at: "2026-12-21T08:59:28.488265+00:00"
---

# Anx Reader

## 出来ること

- READMEによると、EPUB、MOBI、AZW3、FB2、TXT、PDFの閲覧、AIによるマインドマップ・要約・辞書・翻訳、全文対訳表示、注釈の書き出し、読書統計に対応。WebDAVで書籍・注釈・進捗を同期できる。OPDSは開発中。

## 目的・背景

- 複数形式の電子書籍を読み、読書中の調査や注釈管理を同じアプリで行うためのリーダー。

## 依存関係

- ソースビルドにはFlutterとDartのコマンドを使用する。READMEでは電子書籍レンダラーにfoliate-jsを使用すると説明。

## 実行条件

- READMEの配布対象はAndroid、iOS、macOS、Windows。Flutterのバージョン互換性に注意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの配布表から各OSの配布先を選ぶ。ソースから実行する場合はFlutterをインストールし、リポジトリをcloneしてディレクトリに入り、順に `flutter pub get`、`flutter gen-l10n`、`dart run build_runner build --delete-conflicting-outputs`、`flutter run` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
