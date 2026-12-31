---
name: "pdfblood"
genre: "other"
url: "https://github.com/ohernandezdev/pdfblood"
repo: "ohernandezdev/pdfblood"
license: "MIT"
stars: 63
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-31"
forks: 5
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 40998
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はプログラムのサイズを7.8 MBと主張するが、対象リポジトリのREADMEは11 MBと記載している。 投稿ではプログラムのサイズを7.8 MBとする一方、READMEは11 MBと記載している。投稿の性能値（9,000行の台帳や各変換時間）は、添付されたREADMEでは確認できないため投稿者の主張として扱う。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ohernandezdev/status/2137981725724557443"]
fetched_at: "2026-12-31T10:15:45.521942+00:00"
---

# pdfblood

## 出来ること

- READMEによると、PDFからMarkdown・表・テキスト・リンク等を読み取り、PDFの結合・分割・ページ回転や並べ替え・フォーム入力・圧縮・パスワード設定・個人情報の検索と除去ができる。HTML/CSSからPDFを生成する機能も掲載されている。READMEにはHTMLからPDFを作る例として `pdfblood from-html invoice.html -o invoice.pdf` がある。投稿にある速度やメモリ使用量は投稿者の主張で、独立した実測としては確認していない。

## 目的・背景

- READMEは、PDFの読み取り、編集、作成を複数パッケージの代わりに一つのプログラムで扱うことを目的として説明している。HTML/CSSからのPDF生成では、ブラウザーを常駐させずに一つのファイルを出力する手順を示している。

## 依存関係

- READMEは実装を独自コードのBloodと説明し、配布・導入手段としてnpm、pip、Homebrew、Scoop、Nix、リリースファイル等を掲載している。個々の配布方法の依存条件はREADMEの該当手順を参照。

## 実行条件

- READMEはLinux、macOS、Windowsでの実行を掲げ、npm、pip、Homebrew等の導入手順を示している。ブラウザー版も案内されている。投稿の「ブラウザーやCloudflare Workersで動作」「Node、Bun、Deno向けライブラリ」等は、添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例：`npm install -g pdfblood`。PDF生成例：`pdfblood from-html invoice.html -o invoice.pdf`。

## 変更履歴

- 2026-12-31: 初回登録
