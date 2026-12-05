---
name: "hairline"
genre: "other"
url: "https://github.com/lucasmarkes/hairline"
repo: "lucasmarkes/hairline"
license: "MIT"
stars: 4103
language: "TypeScript"
created: "2026-10-01"
updated: "2026-11-13"
forks: 250
open_issues: 7
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 6077
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/3three_AI/status/2125791906022175110"]
fetched_at: "2026-11-26T04:14:01.136701+00:00"
---

# hairline

> 出典の確認日時: 2026-11-26 04:13 UTC ～ 2026-11-26 04:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ポインターの位置や動きに反応する33種類の等角線画を表示する。例として、ポインター周辺の柱が立ち上がる「Terrain」、カードが持ち上がる「Riffle」、コミットグラフのコミットが浮き上がる「Branches」などがある。Reactコンポーネント、またはDOM要素に描画する関数として利用できる。

## 目的・背景

- READMEでは「ポインターに反応する等角線画」と説明されている。個々の図形は、強度を調整したり、テーマに合わせたりできる。

## 依存関係

- READMEによると、依存パッケージはない。React 18以降は任意のpeer dependencyで、`@lucasmarkes/hairline/react`を使う場合に必要。

## 実行条件

- ESM専用。Reactで使う場合はReact 18以降が必要。DOM向けAPIは描画先の要素を受け取り、要素の幅に合わせて5:4のアスペクト比で描画する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm i @lucasmarkes/hairline`でインストールする。Reactでは`import { Terrain } from "@lucasmarkes/hairline/react"`としてコンポーネントを使う。DOMでは`import { terrain } from "@lucasmarkes/hairline"`の後、`terrain(element, { play: true })`で描画できる。

## 変更履歴

- 2026-12-05: 初回登録
