---
name: "HolyArrs"
genre: "other"
url: "https://github.com/HolyArrs/HolyArrs"
repo: "HolyArrs/HolyArrs"
license: "AGPL-3.0"
stars: 3380
language: "Go"
created: "2026-11-09"
updated: "2026-12-05"
forks: 228
open_issues: 151
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 107009
archived: false
flags: ["unverified"]
risk_notes: "容量・メモリの比較値はREADME記載の作者測定で、独立確認していない。投稿では約15 MB・約140 MBとされるが、READMEの記載はダウンロード約16.1 MB、アイドル時約95 MiB（別の比較表では約140 MiB）で、測定条件・版も異なる。実用時の動作や再現性は未確認。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2120778728301347207"]
fetched_at: "2026-12-05T23:17:46.169093+00:00"
---

# HolyArrs

## 出来ること

- 映画、テレビ番組、音楽のライブラリを閲覧・管理し、作品をリクエストしてダウンロード処理につなぐ自ホスト型アプリ。作者はSonarr、Radarr、Lidarr、Prowlarr、Bazarr、Overseerrの6アプリを置き換える用途を説明している。対応アーキテクチャはamd64、arm64、armv7とREADMEに記載。

## 目的・背景

- 作者は、従来の構成では6アプリそれぞれにログイン、ポート、更新、APIキーの管理が必要になるため、単一アプリにまとめる目的で開発したと説明している。容量やアイドルメモリの比較はREADME記載の作者測定値。

## 依存関係

- READMEのDocker Compose例はholyarrs/holyarrsイメージを使用する。設定用ディレクトリと任意のメディア・ダウンロード用ディレクトリをボリュームとして割り当てる。

## 実行条件

- Docker Composeを利用する手順がREADMEに記載されている。ポート6262を公開し、PUID、PGID、TZを設定する例。

対応言語: READMEに英語、スペイン語、フランス語、イタリア語、中国語（簡体字）、韓国語、日本語、ヒンディー語、アラビア語、ロシア語ほかのREADME翻訳へのリンクがある。アプリ内機能の対応言語範囲はこの資料だけでは確認できない。（出典: https://github.com/HolyArrs/HolyArrs）
日本語対応: READMEの日本語翻訳ファイルへのリンクを確認。アプリのUIや作品検索・入力機能が日本語に対応するかは、提示されたREADME部分からは確認できない。（出典: https://github.com/HolyArrs/HolyArrs）

## 最短手順

- READMEの例に従い、docker-compose.ymlを作成してイメージ holyarrs/holyarrs:latest、ポート6262、/config用ボリュームなどを設定し、`docker compose up -d`を実行する。起動後にブラウザーでアプリを開いてownerアカウントを作成し、初期設定でフォルダー、ダウンローダー、Sourceを設定する。

## 変更履歴

- 2026-12-05: 初回登録
