---
name: "Qgis2threejs"
genre: "other"
url: "https://github.com/minorua/Qgis2threejs"
repo: "minorua/Qgis2threejs"
license: "GPL-3.0"
language: "Python"
created: "2013-12-21"
updated: "2027-01-02"
forks: 108
open_issues: 192
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 65
size_kb: 84753
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能の独立検証は行っていない。開発版のビルドにはNode.jsが必要とREADMEにある。"
stars: 663
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130135023504458001"]
fetched_at: "2027-01-02T03:55:56.527900+00:00"
---

# Qgis2threejs

## 出来ること

- QGISのDEMとベクターデータをWebブラウザー上で3D表示し、さまざまな3Dオブジェクトの構築とWeb公開用ファイルの生成ができます。3DモデルをglTF形式で保存でき、READMEは3DCGや3Dプリントでの利用を挙げています。

## 目的・背景

- QGISデータから、ブラウザーで表示する3Dマップや3DCG・3Dプリント向けのglTFモデルを作成するためのQGISプラグインです。

## 依存関係

- READMEによると、JavaScriptライブラリはpackage.jsonに記載されたバージョンを使用し、同梱されています。

## 実行条件

- 開発版を利用するにはNode.jsが必要です。READMEにはJavaScriptファイルのビルド方法として `node scripts/build.mjs` が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発版ではNode.jsをインストールし、リポジトリで `node scripts/build.mjs` を実行してJavaScriptファイルをビルドします。

## 変更履歴

- 2027-01-02: 初回登録
