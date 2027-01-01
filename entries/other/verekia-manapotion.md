---
name: "Mana Potion"
genre: "other"
url: "https://github.com/verekia/manapotion"
repo: "verekia/manapotion"
license: "MIT"
stars: 257
language: "TypeScript"
created: "2024-02-27"
updated: "2026-11-19"
forks: 4
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 2461
archived: false
flags: ["unverified"]
risk_notes: "READMEでは1.0.0未満の間、マイナーバージョン更新で破壊的変更があり得ると説明されています。実行環境のバージョン要件はREADMEに記載がありません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126201857953640926"]
fetched_at: "2027-01-01T03:28:49.908886+00:00"
---

# Mana Potion

## 出来ること

- JavaScriptのゲームやインタラクティブ体験向けに、入力・ブラウザー状態のリスナーとリアクティブストア、メインループ、ヘッドレスの仮想ジョイスティック、ブラウザーAPIヘルパー、Tailwindメディアクエリを提供するとREADMEにあります。React、Vue、Svelte、素のJavaScriptに対応すると説明されています。

## 目的・背景

- ゲーム開発でよく必要になる低レベルのユーティリティとヘルパーを集めたツールキットで、ゲームエンジンやフレームワークではないとREADMEに記載されています。

## 依存関係

- 利用する環境に応じて、Reactは`@manapotion/react`、Vueは`@manapotion/vue`、Svelteは`@manapotion/svelte`、フレームワークを使わない場合は`@manapotion/vanilla`をインストールするようREADMEに記載されています。

## 実行条件

- JavaScript環境で利用し、React、Vue、Svelteまたは素のJavaScript向けの各パッケージを選びます。具体的なNode.jsやブラウザーのバージョン要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象環境向けのパッケージをインストールし、アプリ内に`<Listeners />`を配置します。素のJavaScriptでは`@manapotion/vanilla`から`listeners({})`を呼び出します。READMEには、入力値をメインループやイベントハンドラーから取得する例もあります。

## 変更履歴

- 2027-01-01: 初回登録
