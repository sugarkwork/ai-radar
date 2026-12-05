---
name: "Defuddle"
genre: "other"
url: "https://github.com/kepano/defuddle"
repo: "kepano/defuddle"
license: "MIT"
stars: 10193
language: "TypeScript"
created: "2025-02-27"
updated: "2026-11-21"
forks: 485
open_issues: 122
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 4915
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2119907501076267444"]
fetched_at: "2026-11-26T02:12:49.582327+00:00"
---

# Defuddle

> 出典の確認日時: 2026-11-26 02:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- WebページのURLまたはHTMLから主要コンテンツを抽出し、HTMLまたはMarkdownとして返す。コメント、サイドバー、ヘッダー、フッターなどを除去し、タイトル、著者、説明、公開日、画像、言語、schema.orgデータなどのメタデータも取得する。

## 目的・背景

- Obsidian Web Clipper向けに作られたが、READMEでは任意の環境で動作する設計と説明されている。Mozilla Readabilityと比べ、除去対象をより慎重に判断し、脚注・数式・コードブロックの出力を標準化し、モバイルスタイルを使って不要要素を推定するとしている。READMEは作業中であると明記している。

## 依存関係

- ブラウザー用コアバンドルには依存関係がない。Node.jsではDOM実装が必要で、READMEはlinkedom、jsdom、happy-domを例示している。Node.js向けの導入例ではlinkedomまたはjsdomを使用する。

## 実行条件

- ブラウザー、Node.js、CLIに対応。Node.jsの例では package.json の module format を { "type": "module" } に設定する必要がある。数式のMathMLとLaTeX間のフォールバック変換にはfullまたはNode.jsバンドルが必要。CLIはローカルファイル、URL、標準入力のHTMLを受け付ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsでは `npm install defuddle linkedom` 後、`import { parseHTML } from 'linkedom'` と `import { Defuddle } from 'defuddle/node'` を使い、HTMLからDocumentを作成して `await Defuddle(document, 'https://example.com/article', { markdown: true })` を呼び出す。CLIでは `npx defuddle parse page.html --markdown` のように実行する。

## 変更履歴

- 2026-12-05: 初回登録
