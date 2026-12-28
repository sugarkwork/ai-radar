---
name: "Looseleaf"
genre: "other"
url: "https://github.com/kevintngo/looseleaf"
repo: "kevintngo/looseleaf"
license: "MIT"
stars: 904
language: "TypeScript"
created: "2026-11-01"
updated: "2026-11-01"
forks: 52
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 31524
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125492183046160669"]
fetched_at: "2026-12-28T15:32:53.249234+00:00"
---

# Looseleaf

## 出来ること

- 手描き風のReact + Tailwind v4 + Radixコンポーネントを利用できる。READMEには123コンポーネント、61ブロック、アイコンやステッカー等の素材が記載されている。shadcn/uiのparts、props、data-slot名を維持し、コンポーネントのソースを利用者のリポジトリへ追加する方式。

## 目的・背景

- 紙の表面やペン描線、ステッカー等の見た目を加えつつ、shadcn/ui互換の構造と通常のRadixセマンティクスを保つことを目指す。

## 依存関係

- README記載の構成はReact、Tailwind v4、Radix。導入手順ではshadcn CLIを使い、components.jsonにLooseleafレジストリを登録する。

## 実行条件

- READMEの開発手順はnpm install後にnpm run devでドキュメントサイトを起動する。コンポーネント導入にはshadcn CLIを使用する。対応OSや個別のバージョン要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- components.jsonのregistriesに `"@looseleaf": "https://kevintngo.github.io/looseleaf/r/{name}.json"` を追加し、例として `npx shadcn@latest add @looseleaf/button` を実行する。追加したコンポーネントはソースとしてリポジトリに入る。

## 変更履歴

- 2026-12-28: 初回登録
