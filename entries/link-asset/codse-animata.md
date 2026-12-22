---
name: "Animata"
genre: "link-asset"
url: "https://github.com/codse/animata"
repo: "codse/animata"
license: "MIT"
stars: 3090
language: "TypeScript"
created: "2024-06-10"
updated: "2026-12-22"
forks: 252
open_issues: 4
commits_30d: 86
commit_cadence: "daily"
commits_90d: 92
size_kb: 7831
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135466152302350690"]
fetched_at: "2026-12-22T22:50:09.323425+00:00"
---

# Animata

## 出来ること

- 公式READMEは、React、Tailwind CSS v4、Motionを使う167個のコンポーネントとエフェクトを案内している。内訳はコンポーネント85個、エフェクト75個、セクション7個。テキストエフェクトを含むが、各項目の具体的な対応範囲や効果はコンポーネントごとに確認が必要。

## 目的・背景

- READMEでは、ダッシュボード、フォーム、ランディングページ向けのUI部品を、個別の配布ファイルとしてプロジェクトに追加するライブラリと説明している。

## 依存関係

- READMEに記載された要件はReact 19、Tailwind CSS v4、clsx、tailwind-merge。一部のコンポーネントはmotion、lucide-reactを使い、2項目は@radix-ui/react-iconsを使う。コンポーネントごとの依存は各registry itemに記載される。

## 実行条件

- 新規プロジェクトでは先に「npx shadcn@latest init」を実行し、components.jsonとcn()ヘルパーを用意する。READMEによれば、Animataはnpmパッケージではなく、shadcn CLIにregistry URLを渡して追加する。コンポーネントはcomponentsエイリアス配下に入り、cn()を@/lib/utilsから読み込む。アニメーション部品はframer-motionではなくmotion/reactを読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例は「npx shadcn@latest add https://animata.design/r/graphs/ring-chart.json」。他の項目を追加する場合はREADMEのllms.txtにある項目リンクからカテゴリとslugを確認し、「https://animata.design/r/{category}/{name}.json」の形でregistry URLを指定する。

## 変更履歴

- 2026-12-22: 初回登録
