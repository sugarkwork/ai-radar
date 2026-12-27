---
name: "TubeHaus"
genre: "other"
url: "https://github.com/biolend83/tubehaus"
repo: "biolend83/tubehaus"
license: "AGPL-3.0"
stars: 3710
language: "JavaScript"
created: "2026-10-18"
updated: "2026-12-27"
forks: 273
open_issues: 83
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 43041
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131226215004737729"]
fetched_at: "2026-12-27T22:07:15.064270+00:00"
---

# TubeHaus

## 出来ること

- READMEでは、Googleアカウントなしで動画を視聴でき、広告・トラッキングなしで使えると説明されています。アプリ単体での利用と、自分のサーバーに接続して家族などで共有する利用方法があります。登録情報として、登録チャンネル、履歴、プレイリスト、ダウンロードを端末または管理するサーバーに保持できるとされています。これらの機能・効果はREADMEの説明に基づき、独立した動作検証はしていません。

## 目的・背景

- READMEは、Googleの監視を避けながらYouTubeを利用することを目的として掲げています。

## 依存関係

- READMEのサーバー手順はDocker Composeを推奨しています。具体的な依存関係の一覧は、提示されたREADME本文から確認できません。

## 実行条件

- READMEにはAndroid 8以降、iOS 16以降などのアプリ条件と、Windows・macOS・Linux向け配布形式が記載されています。サーバーはDocker Composeで起動する手順が案内されています。アプリとサーバーは別々にリリースされ、バージョンが一致しない場合があるとREADMEにあります。

対応言語: READMEは日本語版（README.ja.md）、韓国語版、ベトナム語版へのリンクを掲載。アプリ機能で利用者が選べる自然言語の対応範囲は不明。（出典: https://github.com/biolend83/tubehaus）
日本語対応: READMEの日本語版が存在することは確認できる。アプリのUIや機能における日本語対応範囲は不明。（出典: https://github.com/biolend83/tubehaus）

## 最短手順

- サーバーの基本手順は、リポジトリをcloneし、`.env.example`を`.env`へコピーして`TUBEHAUS_SITE`を設定し、`docker compose pull`、`docker compose up -d`を実行します。起動後、`docker compose logs tubehaus`でセットアップコードを確認し、ブラウザーで入力して最初のアカウントを作成します。READMEは、詳細設定を変える前に通常動画を再生して確認するよう案内しています。

## 変更履歴

- 2026-12-27: 初回登録
