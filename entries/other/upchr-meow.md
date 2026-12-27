---
name: "猫窝 Meow"
genre: "other"
url: "https://github.com/upchr/meow"
repo: "upchr/meow"
license: "GPL-3.0"
stars: 208
language: "Java"
created: "2026-11-09"
updated: "2026-12-27"
forks: 21
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 121867
archived: false
flags: ["unverified"]
risk_notes: "READMEの開発声明では、コード・文書・テスト・リリース工程をAI駆動で行い、作者が各版を手作業で検証できないとしています。実用性・各機能の再現性は独立確認していません。投稿の「10家网盘」についてREADMEは10社対応を主張していますが、対象サービス一覧や各社での動作はこの資料から確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2137178182763638848"]
fetched_at: "2026-12-27T20:02:15.896488+00:00"
---

# 猫窝 Meow

## 出来ること

- READMEの説明によると、動画再生、弾幕・字幕、IPTV/ウェブライブ、TVBox・Fongmi等の外部ソース設定、網盤やWebDAV/SMB/ローカルの片庫、WebDAVによる視聴進捗同期に対応します。Windows、macOS、iOS、Android TV、fnOSのアプリに加え、Dockerで起動するWeb構成を案内しています。Bilibiliと红果短剧の内蔵入口も記載されています。これらはREADME上の機能説明で、独立した実機検証結果ではありません。

## 目的・背景

- READMEは「手机、电脑、电视、NAS，同源同进度」を掲げ、共通のVueフロントエンドとソース設定を複数端末で使う構成を説明しています。作者の開発声明では、コード・文書・テスト・リリース工程はAI駆動で、作者は各版を手作業で検証できないとされています。

## 依存関係

- READMEによれば、構成によりNode実行環境、Python実行環境（pyrt/CPython）、またはspider用jar/dexが必要です。READMEは、Nodeは一部端末で追加導入または同梱、PythonはTVでランタイムモジュールを導入し他の一部環境では同梱、と説明しています。個々の外部ソースや機能で必要な依存は異なります。

## 実行条件

- README記載の配布形態は、fnOS用fpk、Android用apk、未署名iOS用ipa、Windows用exe/zip、macOS用dmg、およびDockerバックエンドとブラウザーです。iOS ipaは自署名が必要で、無料Apple IDでは7日で期限切れとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、対象端末向けの最新版をGitHub Releasesから選び、対応する端末ガイドに従ってインストールします。Web/NAS/サーバー利用はDockerを起動し、ブラウザーで `http://<主机>:30010` を開きます。外部ソースは設定の「搜索与源」から構成URLを読み込み、内容を確認してインポートします。

## 変更履歴

- 2026-12-27: 初回登録
