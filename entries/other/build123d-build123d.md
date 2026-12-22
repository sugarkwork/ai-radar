---
name: "build123d"
genre: "other"
url: "https://github.com/build123d/build123d"
repo: "build123d/build123d"
license: "Apache-2.0"
stars: 4231
language: "Python"
created: "2022-07-05"
updated: "2026-12-21"
forks: 395
open_issues: 172
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 51397
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2135260320394608979"]
fetched_at: "2026-12-22T07:19:01.147254+00:00"
---

# build123d

## 出来ること

- Pythonコードで2D・3DのパラメトリックCADモデルを作成し、形状の追加・変形や選択を行える。READMEはOpen Cascadeを幾何カーネルとして挙げ、3Dプリント、CNC加工、レーザー切断などの製造向けモデル作成を説明している。

## 目的・背景

- READMEでは、CAD-as-code向けに、代数的なモデリングとPython統合を備えたフレームワークとして説明されている。

## 依存関係

- READMEはOpen Cascade幾何カーネルを基盤として記載している。その他の依存関係はREADMEから確認できない。

## 実行条件

- READMEのPythonバージョン表示は3.12、3.13、3.14、3.15。OS要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`from build123d import *`で読み込み、`Line`などでエッジを作成し、`make_hull(line.edges())`でスケッチを作成する。`extrude(sketch, amount=2)`のように押し出してソリッドを作成できる。

## 変更履歴

- 2026-12-22: 初回登録
