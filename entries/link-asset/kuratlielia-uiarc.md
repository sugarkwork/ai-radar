---
name: "Arc"
genre: "link-asset"
url: "https://github.com/kuratlielia/uiarc"
repo: "kuratlielia/uiarc"
license: "MIT"
stars: 1560
language: "TypeScript"
created: "2026-09-24"
updated: "2026-11-01"
forks: 77
open_issues: 21
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 31
size_kb: 16930
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・導入情報を整理したもので、個別コンポーネントの実用性や実行結果は独立検証していません。READMEでは一部の紹介項目をArc Proとして別扱いしており、無料リポジトリには含まれません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/awe0_io/status/2121984430957043801"]
fetched_at: "2026-12-19T11:07:48.543317+00:00"
---

# Arc

## 出来ること

- READMEによると、Arcはアニメーションを組み込んだReactコンポーネントとページブロックのライブラリです。CSS Modulesとデザイントークンを使い、Motionによるアニメーション、キーボード操作への対応、各アニメーションのreduced motion経路を備えると説明されています。無料のオープンソース部分には121コンポーネントと22ブロックがあり、各項目にライブプレビューがあります。

## 目的・背景

- READMEは、コンポーネントを利用者が所有するプレーンなソースとして提供し、各項目をプロジェクトに取り込んで変更できるライブラリとして紹介しています。Tailwindは必須ではありません。

## 依存関係

- README記載の要件はReact 19とTypeScriptです。アニメーション用にmotionを使用し、一部の項目ではlucide-reactまたはRadix UIプリミティブも必要です。shadcn CLIは項目に必要な依存関係を導入すると説明されています。

## 実行条件

- READMEではNext.js（App Router）またはViteを利用環境として挙げています。TypeScriptソースはstrict、noUncheckedIndexedAccess、verbatimModuleSyntaxでコンパイルされ、ES2023以上のlibを必要とします。@/* import aliasも必要です。Tailwindは不要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、まずcomponents.jsonのregistriesに「@uiarc」を「https://uiarc.dev/r/{name}.json」として登録し、例として「npx shadcn@latest add @uiarc/button @uiarc/dialog」を実行します。名前空間の登録をせず、項目の完全URLを指定する方法も記載されています。デザイントークンは「npx shadcn@latest add @uiarc/arc-foundation」で追加し、Next.jsならapp/layout.tsx、Viteならsrc/main.tsxで「@/components/arc/foundation.css」を読み込みます。

## 変更履歴

- 2026-12-19: 初回登録
