---
name: "SVGEdit"
genre: "other"
url: "https://github.com/SVG-Edit/svgedit"
repo: "SVG-Edit/svgedit"
stars: 7907
forks: 1762
open_issues: 42
size_kb: 125419
language: "JavaScript"
created: "2014-07-08"
updated: "2026-08-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:36:03.239325+00:00"
---

# SVGEdit

## 出来ること

- モダンブラウザー上で動作するJavaScript製のSVG描画エディター。既存のWebアプリへの組み込みや、基盤のsvgcanvasを利用した独自エディターの構築にも使える。

## 目的・背景

- READMEによると、長くメンテナンスされていなかったツールを刷新し、新たに利用できるようにする取り組みとして説明されている。

## 依存関係

- セルフホストではリポジトリを取得して `npm i` を実行し、`@svgedit/svgcanvas` をビルドする手順が案内されている。

## 実行条件

- READMEでは最近のChrome、Firefox、Safariをサポート対象としている。Webアプリに組み込む場合、エディターを配置するdivに数値の幅と高さが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーから利用する場合はREADME記載のV7ビルドを開く。ローカルでホストする場合は、リポジトリを取得し `npm i`、`npm run build --workspace @svgedit/svgcanvas`、`npm run start` の順に実行する。

## 変更履歴

- 2026-12-04: 初回登録
