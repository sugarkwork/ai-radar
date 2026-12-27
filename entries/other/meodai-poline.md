---
name: "poline"
genre: "other"
url: "https://github.com/meodai/poline"
repo: "meodai/poline"
license: "MIT"
stars: 1282
language: "TypeScript"
created: "2023-01-05"
updated: "2026-06-28"
forks: 70
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3106
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:29:53.080756+00:00"
---

# poline

## 出来ること

- HSLアンカーポイントをもとに色パレットを生成し、HSL値またはCSS文字列として取得できる。点数やアンカー、色の分布に使う位置関数、閉じたループの設定を変更できる。

## 目的・背景

- 色パレット生成用の小規模ライブラリ。READMEでは、極座標を用いてアンカーポイント間に色を配置する仕組みとして説明されている。

## 依存関係

- READMEには依存パッケージの詳細な一覧は記載されていない。

## 実行条件

- npmパッケージとして導入する方法と、unpkg CDNからmjsまたはumd版を読み込む方法がREADMEに記載されている。必要なNode.jsやブラウザーのバージョンはREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで導入する場合は `npm install poline`。JavaScriptでは `import { Poline } from "poline"; const poline = new Poline();` としてインスタンスを作成し、`poline.colors` または `poline.colorsCSS` から生成色を取得する。アンカーを指定する場合は `anchorColors` にHSL値の配列を渡す。

## 変更履歴

- 2026-12-27: 初回登録
