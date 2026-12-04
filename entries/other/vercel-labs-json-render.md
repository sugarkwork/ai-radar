---
name: "json-render"
genre: "other"
url: "https://github.com/vercel-labs/json-render"
repo: "vercel-labs/json-render"
license: "Apache-2.0"
stars: 19871
language: "TypeScript"
created: "2026-01-14"
updated: "2026-11-23"
forks: 1064
open_issues: 140
commits_30d: 23
commit_cadence: "daily"
commits_90d: 47
size_kb: 8585
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120062402091692054"]
fetched_at: "2026-11-27T22:13:42.211740+00:00"
---

# json-render

## 出来ること

- 自然言語プロンプトをもとに、利用側が定義したコンポーネントやアクションのカタログに沿ってJSON形式のUI仕様を生成し、対応するレンダラーで描画する。READMEにはReact、Vue、Svelte、Solid、React Nativeのほか、Next.jsアプリ、動画、PDF、メール、端末UI、3Dシーンなどのパッケージが記載されている。

## 目的・背景

- READMEでは、AI生成UIを事前定義したコンポーネントに制約し、スキーマに沿った予測可能な出力と段階的なストリーミング描画を目指すとしている。これらはREADMEに記載された設計上の説明であり、独立した性能検証ではない。

## 依存関係

- READMEのReact導入例ではnpmで `@json-render/core` と `@json-render/react` をインストールする。shadcn/ui、React Native、Remotion、React PDF、React Email、Vue、Svelte、Solidなど、用途に応じた別パッケージも案内されている。

## 実行条件

- READMEにはTypeScriptのカタログ・レジストリ定義とReactの描画例がある。各パッケージの詳細なランタイム要件や対応する生成モデルは、このREADME抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Reactの場合、`npm install @json-render/core @json-render/react` を実行し、`defineCatalog` でコンポーネントやアクションのカタログを定義する。`defineRegistry` で描画用コンポーネントを登録し、`Renderer` に生成済みの `spec` と `registry` を渡して描画する。

## 変更履歴

- 2026-12-04: 初回登録
