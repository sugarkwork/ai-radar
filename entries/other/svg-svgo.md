---
name: "SVGO"
genre: "other"
url: "https://github.com/svg/svgo"
repo: "svg/svgo"
license: "MIT"
stars: 22845
language: "JavaScript"
created: "2012-08-22"
updated: "2026-11-08"
forks: 1505
open_issues: 293
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6983
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:41:20.067092+00:00"
---

# SVGO

## 出来ること

- SVGの冗長な情報を削除・変換して最適化するNode.jsライブラリ兼コマンドラインアプリケーション。複数ファイルやディレクトリの再帰処理、設定ファイル、組み込み・カスタムプラグイン、Node.js APIに対応する。READMEは、最適化で描画に影響しない情報を除去・変換すると説明している。

## 目的・背景

- ベクター編集ソフトなどから出力されたSVGには、エディタのメタデータ、コメント、非表示要素、既定値や最適でない値などの冗長な情報が含まれることがあり、それらを削除または変換して最適化する。

## 依存関係

- Node.jsライブラリおよびCLIとして提供される。READMEにはnpm、yarn、pnpmによるインストール手順がある。

## 実行条件

- グローバルCLIとして、またはNode.jsプロジェクトに追加して利用できる。READMEには個別ファイルの処理、`-r`/`--recursive`と`-f`/`--folder`を使ったディレクトリの再帰処理、`svgo.config.mjs`または`--config`による設定が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmでCLIをインストールする例: `npm install -g svgo`。個別ファイルは `svgo one.svg two.svg -o one.min.svg two.min.svg` で処理できる。詳しいオプションは `svgo --help` を参照する。

## 変更履歴

- 2026-12-04: 初回登録
