---
name: "ReClip"
genre: "other"
url: "https://github.com/averygan/reclip"
repo: "averygan/reclip"
license: "MIT"
language: "HTML"
created: "2026-03-31"
updated: "2026-07-09"
forks: 1662
open_issues: 80
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 260
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された対応サイト数・サイト対応状況は配布者の説明であり、個別サイトでの動作は未確認。利用時は著作権法と各サービスの利用規約に従う必要がある。"
stars: 11272
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120055607692754982"]
fetched_at: "2026-11-27T20:14:38.989231+00:00"
---

# ReClip

## 出来ること

- 動画URLを入力し、yt-dlpを介して対応サイトから動画または音声を取得するWeb UI。READMEではMP4動画・MP3音声の抽出、品質・解像度選択、複数URLの一括処理、URLの重複排除を機能として挙げている。対応サイトはyt-dlpが対応するサイトと説明されている。

## 目的・背景

- セルフホスト型のオープンソース動画・音声ダウンローダーとして紹介されている。利用は個人向けとされ、著作権法と各プラットフォームの利用規約を守るようREADMEに記載がある。

## 依存関係

- README記載のスタックはPythonとFlaskのバックエンド、Vanilla HTML/CSS/JavaScriptのフロントエンド、yt-dlpとffmpegによるダウンロード・音声抽出。依存パッケージとしてFlaskとyt-dlpを挙げている。

## 実行条件

- READMEはPython 3.8以上を示し、yt-dlpとffmpegのインストールを案内している。Dockerによるビルド・起動手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: yt-dlpとffmpegをインストールし、リポジトリをcloneして `./reclip.sh` を実行する。Web UIで動画URLを貼り、MP4またはMP3を選び、Fetchで情報を読み込んでから品質を選択し、個別または一括でダウンロードする。READMEに記載されたアクセスURLは非公開扱いで省略されている。

## 変更履歴

- 2026-12-04: 初回登録
