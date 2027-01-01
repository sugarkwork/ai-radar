---
name: "Nhost"
genre: "other"
url: "https://github.com/nhost/nhost"
repo: "nhost/nhost"
license: "MIT"
language: "TypeScript"
created: "2021-02-09"
updated: "2027-01-01"
forks: 648
open_issues: 190
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 966781
archived: false
stars: 9425
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137596690358313368"]
fetched_at: "2027-01-01T22:26:48.048714+00:00"
---

# Nhost

## 出来ること

- READMEでは、NhostをGraphQLとSQLを備えたオープンソースのFirebase代替として説明している。構成要素としてPostgreSQL、HasuraによるGraphQL API、認証、ストレージ、Node.jsのサーバーレス関数、ローカル開発用CLIを挙げる。CLIにはMCPサーバーが組み込まれている。

## 目的・背景

- READMEが掲げる開発上の重点は、オープンソース、GraphQL、SQL、開発者体験。ホステッド環境、ローカル開発、自ホストの3つの開始方法を案内している。

## 依存関係

- README記載の構成要素はPostgreSQL、Hasura、Node.js（JavaScript/TypeScriptのサーバーレス関数）。ローカル開発CLIのインストール方法としてHomebrew、Nix、npm系パッケージマネージャー等が案内されている。

## 実行条件

- READMEはCLIのインストール先としてmacOS/Linux、Nix、npm・pnpm・Yarn・Bunを記載し、ローカル開発の開始コマンドとして `nhost login`、`nhost init`、`nhost up` を示す。自ホストについてはdocker-composeの例を案内している。詳細なOS要件や必要バージョンは提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル開発では、README記載のいずれかの方法でNhost CLIをインストールし、`nhost login`、`nhost init`、`nhost up` を実行する。ホステッド環境はサインイン後にNhostアプリを作成する手順、自ホストはリポジトリのdocker-compose例を参照する手順が示されている。

## 変更履歴

- 2027-01-01: 初回登録
