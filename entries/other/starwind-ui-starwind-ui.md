---
name: "Starwind UI"
genre: "other"
url: "https://github.com/starwind-ui/starwind-ui"
repo: "starwind-ui/starwind-ui"
license: "MIT"
stars: 782
language: "TypeScript"
created: "2025-02-21"
updated: "2026-11-29"
forks: 43
open_issues: 8
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 27
size_kb: 27603
archived: false
flags: ["unverified"]
risk_notes: "投稿ではVueとSvelteのアダプターをpublic betaと説明していますが、添付READMEでは公開ベータかどうかを確認できません。READMEは両アダプターを利用可能として説明しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124654411045605821"]
fetched_at: "2026-12-27T06:18:32.777198+00:00"
---

# Starwind UI

## 出来ること

- READMEでは、Tailwind CSSを使った55個のStyledコンポーネントをプロジェクトに追加してカスタマイズできると説明されています。Astro、React、Vue 3.5、Svelte 5向けのアダプターと、共有ランタイムが記載されています。キーボード操作とスクリーンリーダーへの配慮、Tailwind CSS v4によるアニメーションもREADMEの説明です。

## 目的・背景

- コンポーネントのソースコードを利用者のプロジェクトに置き、必要なものだけCLIで追加して理解・変更できるUIライブラリとして紹介されています。

## 依存関係

- READMEはTailwind CSS v4と、Astro、React、Vue 3.5、Svelte 5の各アダプターおよび共有ランタイムに言及しています。個別の依存パッケージ一覧は添付READMEから確認できません。

## 実行条件

- READMEに記載された初期化手順は `npx starwind@latest init`、コンポーネント追加手順は `npx starwind@latest add` です。VueではVite Vue、Astro Vue、Nuxt 3/4など、SvelteではVite、SvelteKit、Astro with Svelteが利用先として挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AstroまたはReactプロジェクトで `npx starwind@latest init` を実行し、続けて `npx starwind@latest add` を実行します。Vueは `npx starwind@latest init --framework vue`、Svelteは `npx starwind@latest init --framework svelte` とREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
