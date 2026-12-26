---
name: "Liquid Glass UI"
genre: "coding-agent"
url: "https://github.com/bilalgursen/liquid-glass"
repo: "bilalgursen/liquid-glass"
stars: 8124
forks: 462
open_issues: 12
size_kb: 2608
language: "TypeScript"
created: "2026-10-29"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2132702079819112845"]
fetched_at: "2026-12-26T10:49:32.637703+00:00"
---

# Liquid Glass UI

## 出来ること

- READMEによると、WebGL2で描画するReact向けグラスUIコンポーネントを提供します。ボタン、タブ、メニュー、ダイアログ、入力欄、スライダーなどが含まれます。AIアシスタントにコンポーネントの選択・導入方法を伝えるskillも案内されています。各コンポーネントの光学効果や動きはREADMEに記載された作者側の説明です。

## 目的・背景

- READMEは、コンポーネントを個別ファイルとしてコピーして利用する構成を説明しています。既存のReactプロジェクトにグラス表現のUIを加える用途を想定しています。

## 依存関係

- README記載の基本要件はReact 19、Tailwind CSS v4、`@/`エイリアスです。一部コンポーネントは`@ui-sdk/core`と`@ui-sdk/react`を必要とします。

## 実行条件

- README記載の導入方法は、`npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json`を実行するか、`src/components/liquid-glass/`をプロジェクトにコピーする方法です。Vue、Svelte、Solid、AngularはREADMEで今後対応予定とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の要件を満たすReactプロジェクトで、shadcn CLIからregistryを追加するかコンポーネントファイルをコピーします。
2. `@/components/liquid-glass`から使うコンポーネントをimportします。
3. READMEの例では`<GlassButton>Get started</GlassButton>`のように配置します。コンポーネントごとのprops、例、導入コマンドはドキュメントページに案内されています。

## 変更履歴

- 2026-12-26: 初回登録
