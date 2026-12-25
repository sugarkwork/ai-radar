---
name: "Keycloak"
genre: "other"
url: "https://github.com/keycloak/keycloak"
repo: "keycloak/keycloak"
stars: 38731
forks: 9429
open_issues: 3856
size_kb: 640294
language: "Java"
created: "2013-07-02"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136160980719587560"]
fetched_at: "2026-12-25T05:26:27.222683+00:00"
---

# Keycloak

## 出来ること

- 公式READMEによると、アプリケーションへの認証追加、サービスの保護、ユーザー連携、強力な認証、ユーザー管理、きめ細かな認可を提供する。元投稿ではSSOにも言及している。

## 目的・背景

- アプリケーション開発時のユーザー保存や認証処理を担うオープンソースのID・アクセス管理基盤。

## 依存関係

- READMEでは配布アーカイブからの起動とDockerイメージによる起動を案内している。Docker経由の場合はDocker実行環境を使用する。その他の依存関係の詳細は添付READMEに記載がない。

## 実行条件

- 配布物ではWindows向けの.batまたは.shスクリプトを使用する。READMEの起動例はstart-devによる開発モード。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ダウンロードページから配布物を取得して展開し、bin/kc.sh start-dev または bin/kc.bat start-dev を実行する。Dockerを使う場合は docker run quay.io/keycloak/keycloak start-dev を実行する。

## 変更履歴

- 2026-12-25: 初回登録
