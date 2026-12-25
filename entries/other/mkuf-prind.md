---
name: "prind"
genre: "other"
url: "https://github.com/mkuf/prind"
repo: "mkuf/prind"
license: "GPL-3.0"
stars: 524
language: "Python"
created: "2021-10-16"
updated: "2026-12-25"
forks: 106
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 9
size_kb: 734
archived: false
flags: ["unverified"]
risk_notes: "投稿文にはSpoolmanとObicoも記載されていますが、添付READMEの確認範囲では対応アプリ一覧に存在する一方、投稿文にある構成の詳細までは確認できません。実機での動作は未検証です。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136210752218538357"]
fetched_at: "2026-12-25T11:48:21.256930+00:00"
---

# prind

## 出来ること

- 3Dプリンター用ソフトウェアをDockerコンテナで実行し、単一のコマンドでKlipperと関連アプリを起動できます。READMEの対応アプリ一覧にはMoonraker、Fluidd、Mainsail、OctoPrint、Spoolman、Obicoなどが掲載されています。

## 目的・背景

- プリンター用ソフトウェアをホストOSの依存から切り離し、古いOSから新しいOSまで利用できるようにすることがREADMEに記載された目的です。

## 依存関係

- DockerとDocker Compose v2が必要です。

## 実行条件

- READMEの開始手順はDockerホスト上でリポジトリをcloneし、ルートディレクトリから実行する前提です。プリンターを使う前に、対象メインボード向けのKlipper MCUコードをビルドして書き込む必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして設定を行い、使用するフロントエンドのプロファイルを指定して `docker compose --profile fluidd up -d` のように起動します。FluiddからMainsailへ切り替える場合は、先に現在のスタックを `down` してから別プロファイルで起動します。

## 変更履歴

- 2026-12-25: 初回登録
