---
name: "Liveline"
genre: "other"
url: "https://github.com/benjitaylor/liveline"
repo: "benjitaylor/liveline"
license: "MIT"
stars: 1055
language: "TypeScript"
created: "2026-02-16"
updated: "2026-06-07"
forks: 83
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 102
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138923229863391586"]
fetched_at: "2027-01-01T14:53:09.437708+00:00"
---

# Liveline

## 出来ること

- READMEでは、React用のリアルタイムアニメーションチャートとして、折れ線、複数系列、ローソク足表示を案内している。WebSocketやポーリング等から時刻・値のデータを渡す例があり、表示窓、クロスヘア、系列切替、読み込み状態などのpropsも説明されている。60fps等の性能表現はREADMEの記載であり、独立した実測結果ではない。

## 目的・背景

- リアルタイムデータをアニメーション付きチャートとして表示するReactコンポーネント。静的なグラフに代えて滑らかな更新表示を作る用途が示されている。

## 依存関係

- pnpmで`liveline`を追加する手順が記載されている。Peer dependencyは`react >=18`。

## 実行条件

- READMEに記載された条件はReact 18以上。親要素に高さを設定し、点列データと最新値をコンポーネントに渡す基本例がある。OSやブラウザの対応範囲はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pnpm add liveline`で導入する。Reactから`Liveline`と`LivelinePoint`をimportし、`data`に`{ time, value }`形式の配列、`value`に最新値を渡す。親要素に高さを指定する。

## 変更履歴

- 2027-01-01: 初回登録
