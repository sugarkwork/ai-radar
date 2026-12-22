---
name: "LDRS"
genre: "other"
url: "https://github.com/GriffinJohnston/ldrs"
repo: "GriffinJohnston/ldrs"
license: "MIT"
language: "TypeScript"
created: "2022-03-31"
updated: "2025-10-22"
forks: 87
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1023
archived: false
stars: 2245
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134937735714730399"]
fetched_at: "2026-12-22T19:40:11.885920+00:00"
---

# LDRS

## 出来ること

- READMEによると、HTML・CSSと軽量なSVGで作られた44種類のローダーをWebコンポーネントおよびReactコンポーネントとして利用できます。サイズ、色、線幅、アニメーション速度を調整できます。React、Vue、Svelte、Solid、プレーンHTMLなどでの利用を説明しています。

## 目的・背景

- Webプロジェクト向けに、軽量でカスタマイズ可能なローダー／スピナーを提供します。READMEはフレームワーク依存がなく、依存パッケージもないと説明しています。

## 依存関係

- READMEは「Zero dependencies」と記載しています。

## 実行条件

- Webコンポーネントはクライアント側で動作し、SSRから除外する必要があるとREADMEに記載されています。ReactコンポーネントではCSSを別途importします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install ldrs を実行します。Reactでは `import { Ring } from 'ldrs/react'` と `import 'ldrs/react/Ring.css'` を記述して `<Ring size={50} speed={1.5} bgOpacity={0.25} />` を使います。Webコンポーネントでは `import 'ldrs/ring'` で自動登録するか、`import { ring } from 'ldrs'` の後に `ring.register()` を呼びます。

## 変更履歴

- 2026-12-22: 初回登録
