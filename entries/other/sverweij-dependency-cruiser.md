---
name: "dependency-cruiser"
genre: "other"
url: "https://github.com/sverweij/dependency-cruiser"
repo: "sverweij/dependency-cruiser"
license: "MIT"
stars: 7575
language: "JavaScript"
created: "2016-11-20"
updated: "2026-12-25"
forks: 331
open_issues: 47
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 63
size_kb: 68116
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136439818020077639"]
fetched_at: "2026-12-26T04:11:11.597409+00:00"
---

# dependency-cruiser

## 出来ること

- JavaScript、TypeScript、LiveScript、CoffeeScriptのプロジェクト依存関係を設定したルールで検証し、違反をテキストまたはグラフで報告する。依存関係グラフはDOT、Mermaid、JSON、CSV、HTML、プレーンテキストなどで出力できる。READMEは循環依存、package.jsonにない依存、孤立モジュール、productionコードからdevDependenciesまたはoptionalDependenciesへの依存を検出するルール例を挙げている。

## 目的・背景

- 依存関係の構造を可視化し、プロジェクト固有の規則に照らして依存関係を検証するためのツール。

## 依存関係

- npm、Yarn、pnpmのいずれかで開発依存としてインストールできる。グラフをSVG化するREADMEの例ではGraphVizの`dot`コマンドも必要。

## 実行条件

- Node.js/npm系のパッケージ管理環境で利用する。READMEのインストール例はnpm、Yarn、pnpm。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install --save-dev dependency-cruiser`（または`yarn add -D dependency-cruiser`、`pnpm add -D dependency-cruiser`）で導入する。
2. `npx dependency-cruiser --init`でプロジェクト向け設定ファイルを作成する。
3. `npx dependency-cruiser src`で設定ルールに基づき検証する。
4. 依存関係グラフをSVGにする場合は、GraphVizの`dot`が使える環境で`npx dependency-cruiser src --include-only "^src" --output-type dot | dot -T svg > dependency-graph.svg`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
