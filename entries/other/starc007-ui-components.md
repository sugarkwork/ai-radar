---
name: "beUI — Motion Component Library"
genre: "other"
url: "https://github.com/starc007/ui-components"
repo: "starc007/ui-components"
license: "MIT"
stars: 2205
language: "TypeScript"
created: "2024-01-31"
updated: "2026-12-18"
forks: 123
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 19270
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2134017607212917133"]
fetched_at: "2026-12-19T02:27:02.103454+00:00"
---

# beUI — Motion Component Library

## 出来ること

- 公式READMEは、React、Next.js、React Native向けに、ボタン、ナビゲーション、メニュー、チャート、AI会話UIなどのアニメーション付きコンポーネントを提供すると説明している。プレビューと利用例があり、ソースを個別に導入して変更できる。キーボード操作と動きを減らす設定への対応はコンポーネントによる。これらはREADMEの説明であり、ここでは実機検証していない。

## 目的・背景

- READMEは、操作状態を伝え、インタラクションのつながりを保つために、スプリング、共有レイアウト、押下フィードバックなどの動きを使う方針を説明している。

## 依存関係

- READMEによると、Web向けはReact、TypeScript、Tailwind CSS、Framer Motionを使用し、React Native向けはExpo、Reanimated、Gesture Handler、Uniwindを使用する。個別コンポーネントごとの依存関係は各コンポーネントの案内を確認する。

## 実行条件

- ライブラリまたはドキュメントサイトをローカルで動かす手順にはBunが必要とREADMEに記載されている。コンポーネントの導入はshadcn/uiで設定したプロジェクトを前提とする方法と、ソースを手動でコピーする方法が示されている。React Native向けの導入には別途セットアップが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- shadcn/ui設定済みのプロジェクトで、例として `npx shadcn@latest add @beui/animated-toast-stack` を実行する。直接URLを使う場合は `npx shadcn@latest add https://beui.dev/r/animated-toast-stack.json`。コンポーネントページには導入コマンドと利用例がある。ローカル開発ではBunを用意し、リポジトリを取得して `bun install`、`bun run dev` の順に実行する。これらはREADME掲載の手順で、動作確認はしていない。

## 変更履歴

- 2026-12-19: 初回登録
