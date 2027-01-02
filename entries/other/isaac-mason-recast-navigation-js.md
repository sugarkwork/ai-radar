---
name: "recast-navigation-js"
genre: "other"
url: "https://github.com/isaac-mason/recast-navigation-js"
repo: "isaac-mason/recast-navigation-js"
license: "MIT"
stars: 477
language: "TypeScript"
created: "2022-08-17"
updated: "2026-10-30"
forks: 60
open_issues: 32
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 15
size_kb: 14511
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2139037046979092953"]
fetched_at: "2027-01-02T14:42:46.422818+00:00"
---

# recast-navigation-js

## 出来ること

- Recastによるナビゲーションメッシュ生成と、Detour APIによる経路探索・空間推論に利用できる。群衆シミュレーションと一時障害物にも対応するとREADMEに記載。

## 目的・背景

- ゲーム環境でのナビゲーションメッシュ生成と、そのメッシュを使った経路探索などをJavaScript/TypeScriptのプロジェクトから利用するためのライブラリ。

## 依存関係

- READMEではRecastおよびDetourライブラリのWebAssembly移植版と説明。three.js連携は@recast-navigation/three、PlayCanvas連携は@recast-navigation/playcanvasとして案内されている。

## 実行条件

- READMEにWebおよびNode.js対応と記載。実行環境の詳細なバージョン条件は、添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 用途に応じて、実行時にメッシュを生成してDetour APIで問い合わせる、静的環境向けに事前生成したRecast形式のメッシュを読み込む、またはメッシュをGLTF/独自形式で出力して外部の問い合わせライブラリを使う方法がREADMEに示されている。簡単な用途にはNavMesh Generatorウェブサイトでモデルから生成しGLTF形式で出力する方法も案内されている。

## 変更履歴

- 2027-01-02: 初回登録
