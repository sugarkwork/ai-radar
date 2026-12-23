---
name: "Contained"
genre: "other"
url: "https://github.com/tdeverx/contained-app"
repo: "tdeverx/contained-app"
license: "unknown"
language: "Swift"
flags: ["unverified"]
risk_notes: "READMEによれば非商用利用限定。GitHub APIのライセンス判定はunknown。実機での動作は未確認。 GitHub APIでライセンスを確認できていません。"
stars: 874
forks: 38
open_issues: 19
size_kb: 14029
created: "2026-06-25"
updated: "2026-11-02"
archived: false
commits_30d: 0
commits_90d: 23
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2122917213648867723"]
fetched_at: "2026-12-23T13:01:20.845304+00:00"
---

# Contained

## 出来ること

- 作者によれば、コンテナの作成・編集・停止・再起動・検査・削除、イメージやボリューム、ネットワークの管理が可能。Composeファイルを編集可能な実行フォームに変換し、特権を伴う実行・編集前にcontainerコマンドを表示する。

## 目的・背景

- Appleのcontainer CLIをSwiftUIの画面から操作するためのアプリ。CLI経由で連携し、個人設定はアプリ内に保持する。現在は1.0未満の開発段階。

## 依存関係

- Appleのcontainer CLI 1.4.1以降をPATHに配置する。ローカル開発にはXcode 26 / Swift 6.2以降が必要。

## 実行条件

- Apple silicon搭載Mac、macOS 26以降。READMEによれば新規インストール時の更新チャネルはNightly。非商用利用限定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Appleのcontainer CLI 1.4.1以降をインストールし、PATHから利用可能にする。
2. GitHub ReleasesからDMGを取得してアプリをインストールする。
3. コンテナ操作時にフォームと表示されるCLIコマンドを確認する。

## 変更履歴

- 2026-12-23: 初回登録
