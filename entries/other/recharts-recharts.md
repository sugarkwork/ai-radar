---
name: "Recharts"
genre: "other"
url: "https://github.com/recharts/recharts"
repo: "recharts/recharts"
license: "MIT"
stars: 27741
language: "TypeScript"
created: "2015-08-07"
updated: "2026-11-24"
forks: 2066
open_issues: 482
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5887304
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/kevindatas/status/2124866592303382910"]
fetched_at: "2026-11-24T09:32:28.462106+00:00"
---

# Recharts

> 出典の確認日時: 2026-11-24 09:31 UTC ～ 2026-11-24 09:32 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Reactアプリでチャートを作成するためのライブラリ。READMEでは、Reactコンポーネントで扱えること、SVG対応、宣言的なコンポーネント構成を主な特徴として挙げている。チャートを軸・ツールチップ・グリッド・系列などの独立したコンポーネントで組み立てる例がある。

## 目的・背景

- Reactアプリでチャートを扱いやすくすることを目的としているとREADMEに記載。

## 依存関係

- README記載のnpm導入コマンドは `npm install recharts react-is`。react-isは利用中のReactパッケージとバージョンを合わせる必要がある。Denoでは `deno add recharts react-is`。

## 実行条件

- Reactアプリで使用する。READMEはnpmをSPA向けの推奨導入方法として案内している。UMDビルドを使う例ではReact、ReactDOM、react-isのUMDスクリプトも読み込み、`window.Recharts`から利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install recharts react-is` を実行する。react-isは利用中のReactと同じバージョンに合わせる。READMEの例にならい、`LineChart`に`XAxis`、`Tooltip`、`CartesianGrid`、`Line`などを配置してチャートを構成する。

## 変更履歴

- 2026-12-05: 初回登録
