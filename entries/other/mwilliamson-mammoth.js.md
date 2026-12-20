---
name: "Mammoth.js"
genre: "other"
url: "https://github.com/mwilliamson/mammoth.js"
repo: "mwilliamson/mammoth.js"
flags: ["unverified"]
risk_notes: "READMEは、入力文書のサニタイズを行わないため、信頼できないユーザー入力には特に慎重に使うよう警告しています。"
stars: 6365
forks: 670
open_issues: 62
size_kb: 1436
language: "JavaScript"
created: "2013-03-29"
updated: "2026-12-13"
archived: false
license: "BSD-2-Clause"
commits_30d: 8
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:31:18.675063+00:00"
---

# Mammoth.js

## 出来ること

- .docx文書をHTMLへ変換します。見出し、リスト、表、脚注・文末脚注、画像、リンクなどに対応し、文書の意味的なスタイルをHTML要素へ変換します。複雑な文書では変換が完全にならない場合があり、表の枠線などの書式は保持されません。

## 目的・背景

- 文書の見た目をそのまま複製するのではなく、意味的な情報を使ってシンプルなHTMLを生成する設計です。

## 依存関係

- READMEにはNode.jsおよびブラウザーでの利用方法と、npmによるインストール方法が記載されています。

## 実行条件

- Node.jsまたはブラウザーで利用できます。CLIでは入力する.docxファイルのパスを指定します。READMEは変換結果をUTF-8のHTML断片として説明しており、文字コードが明示されないため、ブラウザーの既定値によってはUnicode文字が正しく表示されないことがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIでは `npm install mammoth` でインストールし、`mammoth document.docx output.html` を実行します。出力先を省略すると標準出力へ出力されます。JavaScriptでは `var mammoth = require("mammoth");` として読み込み、`mammoth.convertToHtml({path: "path/to/document.docx"})` を呼び出します。

## 変更履歴

- 2026-12-20: 初回登録
