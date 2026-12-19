---
name: "Its Hover"
genre: "link-asset"
url: "https://github.com/itshover/itshover"
repo: "itshover/itshover"
license: "Apache-2.0"
stars: 2755
language: "TypeScript"
created: "2025-12-29"
updated: "2026-12-07"
forks: 167
open_issues: 68
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 9
size_kb: 8848
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: Features欄はMIT licensedと記載するが、READMEのLicense欄はApache 2.0を示している。ライセンスの記述が矛盾する。 READMEのFeatures欄はMITライセンスと記載する一方、License欄はApache 2.0を示しており、記述が食い違う。ライセンス条件は確定できない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2134017607212917133"]
fetched_at: "2026-12-19T02:27:45.217881+00:00"
---

# Its Hover

## 出来ること

- READMEでは、React向けのアニメーションアイコンライブラリとして説明されている。ホバー時に動くアイコンをReactコンポーネントとして利用でき、ソース、アニメーション、線幅、色をカスタマイズできるとしている。アイコンはUI、SNS、技術、操作、通貨、ステータスなどのカテゴリを含む。これらはREADMEの説明であり、独立した性能評価ではない。

## 目的・背景

- READMEは「Icons designed to move with intent, not decoration」と説明し、装飾目的ではなく意図のある動きを持つアイコンを掲げている。

## 依存関係

- READMEのTech Stack欄にはNext.js 16、React 18+、motion/react、Tailwind CSS 4、shadcn/uiが記載されている。手動導入手順では依存パッケージとしてmotionをインストールする。

## 実行条件

- README記載のCLI手順はnpxとshadcn CLIを使い、アイコンのJSONを追加する。手動導入ではnpmでmotionを導入し、icons/内のコンポーネントをプロジェクトへコピーして利用する。具体的なNode.jsのバージョンやOS要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIを使う場合は `npx shadcn@latest add https://itshover.com/r/[icon-name].json` を実行する。手動の場合は `npm install motion` を実行し、`icons/`からアイコンコンポーネントをプロジェクトへコピーして、`import GithubIcon from "@/icons/github-icon";` のように読み込み、React内で使う。

## 変更履歴

- 2026-12-19: 初回登録
