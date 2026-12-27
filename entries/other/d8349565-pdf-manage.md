---
name: "纸序 PDF (ZhiXu PDF)"
genre: "other"
url: "https://github.com/d8349565/pdf-manage"
repo: "d8349565/pdf-manage"
license: "MIT"
stars: 386
language: "Python"
created: "2026-10-10"
updated: "2026-12-25"
forks: 34
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25183
archived: false
flags: ["unverified"]
risk_notes: "PDF翻訳で外部サービスが必要か、利用条件や料金があるかはREADMEから確認できない。OCRの高速認識など一部機能には別途OCRパッケージが必要。READMEは現行ソースの説明で、ダウンロード版の仕様は対応するリリースノートで確認するよう案内されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2132014155498459269"]
fetched_at: "2026-12-27T02:55:22.508314+00:00"
---

# 纸序 PDF (ZhiXu PDF)

## 出来ること

- PDF・OFD・画像の閲覧、ページ整理、結合・分割・圧縮、注釈、スキャン画像の補正、OCR、PDF翻訳、PDF比較（実験的機能）、PDFとWord・Excel・TXT・画像間の変換、印刷に対応するとREADMEに記載。カラー手書きの除去や折りたたみ冊子の印刷も機能一覧にある。

## 目的・背景

- Windows向けの無料・オープンソースPDFツールとして紹介されている。READMEは文書をローカルで処理し、アカウント不要と説明している。

## 依存関係

- インストーラー版・ポータブル版は別途Pythonのインストール不要。OCRの高速なネイティブ認識などを使うには、別のOCRパッケージが必要な場合がある。その他の依存関係はREADMEに記載なし。

## 実行条件

- Windows x64。インストーラー版は配布されたセットアップ実行ファイルを起動する。ポータブル版はZIP全体を展開し、`_internal`と`portable.ini`を実行ファイルと同じ場所に置いて、書き込み可能な専用フォルダーから起動する。

対応言語: アプリのインターフェースは英語、簡体字中国語、繁体字中国語、日本語、韓国語、ドイツ語、フランス語、スペイン語に対応。これはUI言語の記載であり、翻訳機能の入出力言語一覧はREADMEに記載なし。（出典: https://github.com/d8349565/pdf-manage）
日本語対応: 日本語UIに対応。PDF翻訳の日本語入出力対応はREADMEから確認できない。（出典: https://github.com/d8349565/pdf-manage）

## 最短手順

- GitHubの最新リリースから`ZhiXuPDF-Setup.exe`を入手して実行するか、`ZhiXuPDF-Portable-vX.Y.Z.zip`を展開して`ZhiXuPDF.exe`を起動する。PDF・OFD・画像をウィンドウへドロップするか、Fileメニューから開く。OCRはPDFを開いてTools → Text Recognition (OCR)を選ぶ。

## 変更履歴

- 2026-12-27: 初回登録
