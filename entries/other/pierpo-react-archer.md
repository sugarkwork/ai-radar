---
name: "React Archer"
genre: "other"
url: "https://github.com/pierpo/react-archer"
repo: "pierpo/react-archer"
license: "MIT"
stars: 1349
language: "TypeScript"
created: "2018-02-27"
updated: "2026-12-21"
forks: 76
open_issues: 15
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 10176
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136369130190385319"]
fetched_at: "2026-12-25T23:37:37.582497+00:00"
---

# React Archer

## 出来ること

- React内のDOM要素間に矢印を描画する。READMEの例では、要素ID、接続先、始点・終点のアンカー、線のスタイル、ラベルを指定している。

## 目的・背景

- Reactの要素間の関係を矢印で示すためのライブラリ。READMEには公式ドキュメント、ライブ例、APIリファレンス、トラブルシューティングへの案内がある。

## 依存関係

- 利用時の導入方法として `npm install react-archer --save` または `yarn add react-archer` が記載されている。

## 実行条件

- READMEの使用例はReactコンポーネント内で `ArcherContainer` と `ArcherElement` を使う。対応するReactの版や詳細な環境要件は、提示されたREADMEには記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install react-archer --save`（または `yarn add react-archer`）で導入し、`ArcherContainer` 内に `ArcherElement` を配置する。各要素に `id` を付け、`relations` の `targetId` で接続先を指定する。

## 変更履歴

- 2026-12-25: 初回登録
