---
name: "Obsidian API"
genre: "other"
url: "https://github.com/obsidianmd/obsidian-api"
repo: "obsidianmd/obsidian-api"
license: "MIT"
stars: 2375
language: "unknown"
created: "2020-10-26"
updated: "2026-12-03"
forks: 281
open_issues: 24
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 13
size_kb: 431
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2130640361202548975"]
fetched_at: "2026-12-28T13:24:17.959146+00:00"
---

# Obsidian API

## 出来ること

- Obsidianプラグイン向けのAPI型定義を提供する。READMEでは、Vault、Workspace、MetadataCacheなどの主要インターフェースや、リボンアイコン、コマンド、設定タブ、ビュー、プラグインデータの保存・読み込みに使う機能を紹介している。

## 目的・背景

- Obsidian APIを使ったプラグイン開発のための型定義を提供するリポジトリ。APIドキュメントとサンプルプラグインの案内もある。

## 依存関係

- READMEでは、プラグインのmain.jsに外部依存関係をバンドルする必要があると説明している。具体的な依存パッケージやバージョンはこのREADMEに記載されていない。

## 実行条件

- READMEはプラグイン構造としてmanifest.jsonとmain.jsを説明し、manifest.jsonのminAppVersionで必要なObsidian最低バージョンを指定するとしている。リポジトリ自体の実行手順や開発環境の詳細はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内するサンプルプラグインのテンプレートを参照し、manifest.jsonにプラグイン情報を設定する。main.jsからrequire('obsidian')でAPIを読み込み、Pluginを継承する既定クラスをexportする。イベント登録にはthis.registerEvent、永続するDOM要素のイベントにはthis.registerDomEvent、setIntervalにはthis.registerIntervalを使う。

## 変更履歴

- 2026-12-28: 初回登録
