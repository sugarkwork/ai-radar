---
name: "PHP Interpreter"
genre: "other"
url: "https://github.com/php/php-src"
repo: "php/php-src"
stars: 42051
forks: 8582
open_issues: 2528
size_kb: 703949
language: "C"
created: "2011-06-16"
updated: "2026-12-23"
archived: false
license: "BSD-3-Clause"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2134027170280353971"]
fetched_at: "2026-12-23T08:08:45.759167+00:00"
---

# PHP Interpreter

## 出来ること

- PHPインタプリタの実装を調査し、ソースからビルドしてテストを実行できる。READMEには開発用ビルドとテスト対象の指定方法が記載されている。

## 目的・背景

- PHPはWeb開発に適した汎用スクリプト言語。公式リポジトリは処理系の開発、バグ修正、機能提案のための資料を提供している。

## 依存関係

- Gitからの最小ビルドにはautoconf、bison、re2cが必要。デフォルトビルドではlibxml2とlibsqlite3も必要とREADMEに記載されている。

## 実行条件

- READMEはUbuntu、Fedora、macOSの依存関係導入例を掲載している。Windowsのソースビルドは専用ガイドを参照。インストール時の権限は配置先に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、OSに応じた依存関係を導入する。リポジトリ直下で `./buildconf`、`./configure --enable-debug`、`make -j4` の順に実行する。成功後は `make test` でテストを実行する。特定のテストには `make TESTS=tests/lang/ test` を使用できる。

## 変更履歴

- 2026-12-23: 初回登録
