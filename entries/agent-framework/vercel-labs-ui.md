---
name: "UI SDK"
genre: "agent-framework"
url: "https://github.com/vercel-labs/ui"
repo: "vercel-labs/ui"
license: "Apache-2.0"
stars: 9299
language: "TypeScript"
created: "2026-10-26"
updated: "2026-12-27"
forks: 361
open_issues: 210
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 28038
archived: false
flags: ["unverified"]
risk_notes: "READMEはベータ版と明記し、API・ドキュメント・動作が一般提供前に変わる可能性を記載。機能の記述はリポジトリの説明に基づき、独立した実機検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2125088269322825943"]
fetched_at: "2026-12-27T21:23:49.954583+00:00"
---

# UI SDK

## 出来ること

- キーボード操作、フォーカス、選択、dismissal、ポップアップ、ドラッグ＆ドロップと、それらに必要なARIAを共通の振る舞いとして扱う。React、Vue、Svelte、Solid、Web Components、Angular用アダプターをREADMEに記載。

## 目的・背景

- エージェントが次世代のユーザーインターフェースを構築・操作するための振る舞いライブラリとして紹介されている。

## 依存関係

- READMEの導入例は `@ui-sdk/core` と利用するフレームワーク用パッケージ（例: `@ui-sdk/react`）をnpmでインストールする。

## 実行条件

- READMEは具体的なNode.js/npmのバージョンやOS要件を示していない。ベータ版で、フレームワーク、API、ドキュメント、振る舞いが変更される可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `npm install @ui-sdk/react @ui-sdk/core`。他の対応先では `@ui-sdk/react` を `@ui-sdk/vue`、`@ui-sdk/svelte`、`@ui-sdk/solid`、`@ui-sdk/web`、`@ui-sdk/angular` に置き換える。続けて `npx skills@latest add vercel-labs/ui --skill ui-sdk` でエージェント用スキルを追加する手順が記載されている。

## 変更履歴

- 2026-12-27: 初回登録
