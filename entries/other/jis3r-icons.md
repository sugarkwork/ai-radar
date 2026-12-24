---
name: "moving icons"
genre: "other"
url: "https://github.com/jis3r/icons"
repo: "jis3r/icons"
license: "MIT"
stars: 478
language: "Svelte"
created: "2024-11-05"
updated: "2026-12-23"
forks: 13
open_issues: 11
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 27
size_kb: 4644
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2135983423227658336"]
fetched_at: "2026-12-24T17:36:52.286354+00:00"
---

# moving icons

## 出来ること

- Lucide由来の500種類以上のアイコンをSvelteコンポーネントとして利用できます。READMEでは、アイコンはホバー時に自動でアニメーションし、`animate` propでも外部からアニメーションを制御できると説明されています。

## 目的・背景

- READMEによると、LucideアイコンをSvelte向けにネイティブ実装したコレクションです。

## 依存関係

- READMEでは依存関係なしと記載されています。npm経由で導入する場合は `@jis3r/icons` をインストールします。

## 実行条件

- Svelte 5向けで、SvelteおよびSvelteKitプロジェクトに対応するとREADMEに記載されています。アニメーションは `prefers-reduced-motion` を現状考慮しないため、必要な場合は利用側で制御するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `npm i @jis3r/icons` を実行し、Svelteファイルで `import { Bell } from '@jis3r/icons';` のように読み込みます。`<Bell size={16} />` のように配置できます。個別アイコンのサブパス読み込みや、shadcn-svelte registryから追加する方法もREADMEにあります。

## 変更履歴

- 2026-12-24: 初回登録
