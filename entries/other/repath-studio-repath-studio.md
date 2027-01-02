---
name: "Repath Studio"
genre: "other"
url: "https://github.com/repath-studio/repath-studio"
repo: "repath-studio/repath-studio"
license: "AGPL-3.0"
stars: 178
language: "Clojure"
created: "2021-06-07"
updated: "2026-12-29"
forks: 4
open_issues: 20
commits_30d: 64
commit_cadence: "daily"
commits_90d: 100
size_kb: 14017
archived: false
flags: ["unverified"]
risk_notes: "ベータ段階とREADMEに記載。実行にはNode.js 26以上、Java SDK 8以上、Clojureが必要。投稿の「Web・Electronデスクトップアプリ」についてはREADMEでデスクトップアプリのビルド手順を確認できるが、利用者向けの配布・実行条件は確認できていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130203225601294773"]
fetched_at: "2027-01-02T02:06:07.721351+00:00"
---

# Repath Studio

## 出来ること

- SVGベクター編集に、コード評価で形状を生成したりエディターを拡張したりできる対話シェルを備える。READMEではClojureScript、JavaScript、Pythonをサポートすると説明。SVGのSMILアニメーションの作成・編集にも対応し、操作履歴をツリー状に保持する。

## 目的・背景

- 手続き型ツールと従来のデザイン作業を組み合わせ、SVG仕様を活用しながら利用者がSVGを学べるエディターを目指す。

## 依存関係

- ローカル開発にはNode.js 26以上、Java SDK 8以上、Clojureが必要。

## 実行条件

- 公式READMEの開発手順では、リポジトリをcloneして `npm install && npm run dev` を実行する。Webアプリはビルド後にブラウザーで開き、Electronアプリは別のターミナルで `npm run electron` を実行する。Webアプリのみをビルド・監視する `dev-web` も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 26以上、Java SDK 8以上、Clojureを用意し、`git clone https://github.com/repath-studio/repath-studio.git`、`cd repath-studio`、`npm install && npm run dev` の順に実行する。Electronアプリを起動する場合は別のターミナルで `npm run electron` を実行する。

## 変更履歴

- 2027-01-02: 初回登録
