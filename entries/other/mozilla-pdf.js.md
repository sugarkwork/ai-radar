---
name: "PDF.js"
genre: "other"
url: "https://github.com/mozilla/pdf.js"
repo: "mozilla/pdf.js"
stars: 54306
forks: 10781
open_issues: 441
size_kb: 231049
language: "JavaScript"
created: "2011-04-26"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T21:03:50.426961+00:00"
---

# PDF.js

## 出来ること

- HTML5を利用したPDFビューアー。Web標準に基づくPDFの解析・描画を提供する。Webアプリではnpmのpdfjs-distを利用できる。

## 目的・背景

- Mozillaが支援するコミュニティ主導のオープンソースプロジェクト。汎用的なPDF解析・描画基盤の構築を目指す。文書検索エンジン全体の機能はREADMEでは確認できない。

## 依存関係

- ソースからの開発にはGit、Node.js、npmを使用する。

## 実行条件

- Modern browsers版は最新のJavaScript機能のネイティブ対応を前提とする。旧ブラウザー向けのlegacy版もある。開発時はローカルWebサーバーを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone https://github.com/mozilla/pdf.js.git
2. cd pdf.js
3. Node.jsを用意して npm install
4. npx gulp server
5. ビューアーでメニューまたはドラッグ＆ドロップからPDFを開く。
配布用ビルドは npx gulp generic。旧ブラウザー向けは npx gulp generic-legacy。

## 変更履歴

- 2026-12-20: 初回登録
