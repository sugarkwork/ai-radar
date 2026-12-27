---
name: "OSV-Scanner"
genre: "other"
url: "https://github.com/google/osv-scanner"
repo: "google/osv-scanner"
license: "Apache-2.0"
stars: 11888
language: "Go"
created: "2022-11-14"
updated: "2026-12-23"
forks: 930
open_issues: 115
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 46114
archived: false
flags: ["unverified"]
risk_notes: "投稿文は複数ツールをまとめて紹介しており、APIキーなどの漏えい検出がOSV-Scanner自身の機能だとは確認できない。READMEの記載は最新のV2 beta向けで、V1とは手順・仕様が異なる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137213918175248578"]
fetched_at: "2026-12-27T23:30:57.601442+00:00"
---

# OSV-Scanner

## 出来ること

- 依存関係をOSVデータベースと照合して既知の脆弱性を探す。対応するパッケージファイルを含むディレクトリの再帰スキャン、コンテナイメージのスキャン、依存ライセンスの確認、ローカルデータベースを使ったオフラインスキャンに対応するとREADMEに記載。ガイド付き修正は実験的機能として、指定条件に沿ったパッケージ更新案を提示する。

## 目的・背景

- OSVデータベースの公式フロントエンドとOSV-ScalibrのCLIとして、プロジェクトの依存関係と影響する脆弱性を結び付けるツール。脆弱性情報の検索が主な用途で、投稿文にある秘密情報の検出については、このリポジトリのREADMEからOSV-Scannerの機能とは確認できない。

## 依存関係

- ソースからインストールする場合、READMEはcgoを無効にしてGoでインストールする方法を案内している。

## 実行条件

- READMEはプラットフォーム向けのビルド済みバイナリの利用を推奨。ソースからのインストール例は `CGO_ENABLED=0 go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するパッケージファイルを含むディレクトリを再帰スキャンする例: `osv-scanner scan source -r /path/to/your/dir`。コンテナ例: `osv-scanner scan image my-image-name:tag`。

## 変更履歴

- 2026-12-27: 初回登録
