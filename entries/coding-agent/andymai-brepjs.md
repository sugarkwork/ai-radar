---
name: "brepjs"
genre: "coding-agent"
url: "https://github.com/andymai/brepjs"
repo: "andymai/brepjs"
license: "Apache-2.0"
stars: 161
language: "TypeScript"
created: "2026-02-01"
updated: "2026-12-23"
forks: 13
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 146603
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2135977068357910577"]
fetched_at: "2026-12-24T07:30:56.690498+00:00"
---

# brepjs

## 出来ること

- TypeScriptで正確な境界表現（B-Rep）のソリッドを作成し、ブーリアン演算、フィレット、面取り、シェル化、測定、STEP出力を行うCADライブラリ。READMEは、筐体、ブラケット、治具など製造可能な形状に向く一方、有機的なスカルプトや高密度ラティスには向かないと説明している。AIエージェントが部品を作成・検証できるとも記載されている。

## 目的・背景

- 作者はgridfinitylayouttool.comでブラウザー上のパラメトリックCADが必要になり、JavaScript/TypeScriptのエコシステムで使えるCADライブラリとして開発したと説明している。型安全性を中心に据え、コンパイル時に幾何形状の不変条件を検査する設計としている。

## 依存関係

- READMEの基本導入では `brepjs` と `occt-wasm` をnpmでインストールする。`occt-wasm` は幾何カーネルで、別パッケージとして提供される。検証CLIの例では `brepjs-cad` も使用する。

## 実行条件

- Node.js 24以降、または現行ブラウザー。`brepjs/quick` の初期化方法はESMのみ。READMEにはブラウザーのplaygroundも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 空のフォルダーで `npx -y -p brepjs-cad brep init bracket` を実行してひな形を作り、`npx -y -p brepjs-cad brep verify bracket/bracket.brep.ts` でカーネル上のビルドとレポートを行う。プロジェクトに導入する場合は `npm i -D brepjs brepjs-cad occt-wasm` の後、`npx brep verify part.brep.ts` を実行する。

## 変更履歴

- 2026-12-24: 初回登録
