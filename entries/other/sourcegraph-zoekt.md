---
name: "Zoekt"
genre: "other"
url: "https://github.com/sourcegraph/zoekt"
repo: "sourcegraph/zoekt"
license: "Apache-2.0"
stars: 2165
language: "Go"
created: "2018-10-01"
updated: "2026-12-21"
forks: 277
open_issues: 37
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 100
size_kb: 15437
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136699780630024275"]
fetched_at: "2026-12-26T15:11:49.995501+00:00"
---

# Zoekt

## 出来ること

- ソースコードを対象に、部分文字列検索と正規表現検索を行えます。AND・OR・NOTを含むクエリ言語に対応し、単一または複数リポジトリを検索できます。READMEでは、シンボル一致などのコード関連シグナルを使った検索結果の順位付けも説明されています。

## 目的・背景

- コードベースの検索を目的としたテキスト検索エンジンです。READMEは、トライグラム索引と構文解析に基づく設計が多様なプログラミング言語で機能すると説明しています。

## 依存関係

- コマンドのインストール例はGoの`go install`を使います。シンボル情報を順位付けに利用するため、Universal ctagsの導入も推奨されています。

## 実行条件

- READMEのコマンド例は、Goのバイナリインストール先がPATHに含まれることを前提としています。ローカルでコマンドを使う方法のほか、索引サーバーとWebサーバーを使う方法、コンテナイメージを使う方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルのGitリポジトリを索引化して検索する例です。

```sh
go install github.com/sourcegraph/zoekt/cmd/zoekt-git-index@latest
zoekt-git-index -index ~/.zoekt /path/to/repo

go install github.com/sourcegraph/zoekt/cmd/zoekt@latest
zoekt 'hello'
zoekt 'hello file:README'
```

## 変更履歴

- 2026-12-26: 初回登録
