---
name: "Takumi"
genre: "other"
url: "https://github.com/kane50613/takumi"
repo: "kane50613/takumi"
license: "Apache-2.0"
stars: 3304
language: "Rust"
created: "2025-06-01"
updated: "2026-12-26"
forks: 97
open_issues: 72
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 388711
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2132607885041426920"]
fetched_at: "2026-12-26T17:57:59.090223+00:00"
---

# Takumi

## 出来ること

- READMEでは、TakumiをRust製レイアウトエンジンとして説明し、JSX・HTML・CSSから画像、SVG、PDF、paint treeを生成できるとしています。画像形式にはPNG、JPEG、WebP、ICO、raw RGBA、SVGのほか、animated WebP、APNG、GIFが記載されています。PDFは選択可能なテキストを含むページ形式または単一ページ形式です。

## 目的・背景

- レイアウト済みのツリーを複数の出力バックエンドで使い、headless browserなしに描画する構成です。READMEは、ブラウザのCSS全体を実装するものではなく、ページスクリプトも実行しないと説明しています。

## 依存関係

- READMEによると、レイアウト実装はChromiumのBlinkを移植したもので、テキスト整形にHarfRust、フォント読み込みにSkrifaを使用します。

## 実行条件

- READMEはNode.js、Bun、Cloudflare Workers、ブラウザのWebAssembly実行環境、およびRustを挙げています。Node.js/Bun向けにはOS別のprebuilt native bindings、Workersとブラウザ向けにはWebAssemblyと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 画像出力の例では `bun i takumi-js` でパッケージを導入し、TSXから `render()` を呼び出して幅1200・高さ630のPNGを生成、`node:fs/promises` の `writeFile` で保存します。PDFは `bun i takumi-pdf`、paint treeは `bun i takumi-paint` がREADMEに記載された導入例です。

## 変更履歴

- 2026-12-26: 初回登録
