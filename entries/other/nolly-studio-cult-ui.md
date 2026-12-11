---
name: "Cult UI"
genre: "other"
url: "https://github.com/nolly-studio/cult-ui"
repo: "nolly-studio/cult-ui"
stars: 7980
forks: 436
open_issues: 16
size_kb: 221991
language: "TypeScript"
created: "2024-05-28"
updated: "2026-10-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 24
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/awe0_io/status/2121247763459658218"]
fetched_at: "2026-12-11T17:20:53.151339+00:00"
---

# Cult UI

## 出来ること

- 公式READMEはCult UIを、shadcn/uiプロジェクトに追加できる150以上のアニメーションコンポーネント集と説明しています。例としてGlobe、Kanban board、Mac screenなどが掲載されています。

## 目的・背景

- READMEは、コンポーネントのソースを利用者のプロジェクトへコピーするshadcn/ui registry itemとして提供し、「you own the code」と説明しています。

## 依存関係

- READMEによると、コンポーネントはTailwind CSS v4とshadcnのテーマトークンを使用し、多くはMotionでアニメーションします。個々のコンポーネントの依存関係は各ドキュメントページに記載されるとのことです。

## 実行条件

- READMEには、任意のshadcn/uiプロジェクトへ追加できるとあります。必要な環境の詳細なバージョン条件はREADMEで確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `npx shadcn@latest add https://www.cult-ui.com/r/shift-card.json` を実行します。README記載の別手順では、`components.json` に `"@cult-ui": "https://www.cult-ui.com/r/{name}.json"` を登録してから、`npx shadcn@latest add @cult-ui/shift-card` を実行します。

## 変更履歴

- 2026-12-11: 初回登録
