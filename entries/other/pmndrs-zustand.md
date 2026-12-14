---
name: "Zustand"
genre: "other"
url: "https://github.com/pmndrs/zustand"
repo: "pmndrs/zustand"
license: "MIT"
stars: 59193
language: "TypeScript"
created: "2019-04-09"
updated: "2026-12-07"
forks: 2913
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 15
size_kb: 8187
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/m4lkxx/status/2132148668354441530"]
fetched_at: "2026-12-14T05:49:07.658875+00:00"
---

# Zustand

## 出来ること

- React向けの状態管理ストアを作成し、コンポーネントからフックで状態を選択して利用できます。READMEでは、React依存なしのコア利用方法も紹介されています。

## 目的・背景

- READMEは、簡潔なFlux原則に基づく、小さく高速でスケーラブルな状態管理手段と説明しています。これはREADMEの説明であり、独立した性能測定ではありません。

## 依存関係

- React利用時はフックを使います。READMEにはReact依存なしで`zustand/vanilla`からコアを利用する方法も記載されています。

## 実行条件

- READMEの導入例は`npm install zustand`です。具体的なNode.js、React、OSのバージョン条件は添付READMEの範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install zustand`を実行します。2. `import { create } from 'zustand'`で`create`を読み込み、`create((set) => ({ count: 0, increase: () => set((state) => ({ count: state.count + 1 })) }))`のようにストアを作ります。3. コンポーネント内で`useStore((state) => state.count)`のように状態を選択します。

## 変更履歴

- 2026-12-14: 初回登録
