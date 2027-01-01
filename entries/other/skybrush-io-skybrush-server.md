---
name: "Skybrush Server"
genre: "other"
url: "https://github.com/skybrush-io/skybrush-server"
repo: "skybrush-io/skybrush-server"
license: "GPL-3.0"
stars: 134
language: "Python"
created: "2022-05-09"
updated: "2026-12-30"
forks: 82
open_issues: 3
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 11472
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、コミュニティ版のビルドにprivate依存関係は不要だが、uvでロックファイルを再生成する場合、proまたはcollmot extrasの依存を残すとprivate package indexへの接続を試みることがある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:27:15.953992+00:00"
---

# Skybrush Server

## 出来ること

- Skybrush ServerはSkybrushエコシステムのサーバーコンポーネントで、ドローンとの通信チャネルを扱い、Skybrush Liveなどのフロントエンドが接続先ドローンの種類を意識せずに通信できるよう抽象化する。時計、RTK補正ソース、天候プロバイダーなどの機能も提供し、拡張モジュールを起動時または実行中に読み込める。

## 目的・背景

- フロントエンドアプリが個々のドローンの通信方式を直接扱わずに済むよう、通信と機種差をサーバー側で抽象化する。

## 依存関係

- READMEのインストール手順ではuvを使い、uv syncで依存関係とサーバーをプロジェクト内の.venvへ導入する。community版のビルドにはprivate依存関係は不要。uv.lockを再生成する際は、proまたはcollmot extrasに紐づく依存をpyproject.tomlから除く必要がある場合がある。

## 実行条件

- README記載の手順は、uvを導入し、リポジトリをチェックアウトした後、uv syncを実行してuv run skybrushdでサーバーを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uvをインストールする。
2. skybrush-io/skybrush-serverをチェックアウトする。
3. リポジトリ内で `uv sync` を実行する。
4. `uv run skybrushd` で起動する。

## 変更履歴

- 2027-01-01: 初回登録
