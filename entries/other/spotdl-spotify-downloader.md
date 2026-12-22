---
name: "spotDL"
genre: "other"
url: "https://github.com/spotDL/spotify-downloader"
flags: ["unverified"]
risk_notes: "著作権のある楽曲の無許可ダウンロードは作者が支持していない。対応する自然言語は不明。"
repo: "spotDL/spotify-downloader"
stars: 27248
forks: 2370
open_issues: 103
size_kb: 167974
language: "Python"
created: "2016-07-06"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 60
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Venomz0_/status/2134115740345385121"]
fetched_at: "2026-12-22T14:46:02.985066+00:00"
---

# spotDL

## 出来ること

- Spotifyのプレイリストの曲をYouTubeで探して取得し、アルバムアート、歌詞、メタデータを付加する。メタデータのみの保存や既存ファイルのメタデータ更新にも対応する。Web UIは単曲の取得に限定される。

## 目的・背景

- Spotifyの曲情報を使い、音源はYouTubeから取得する方式。作者によると、プレイリストとの同期では追加曲を取得し、削除された曲のファイルを削除する。

## 依存関係

- FFmpegが必須。YouTube取得にはyt-dlpを使用する。作者は一部の動画の取得に必要となるDenoの導入を強く推奨している。

## 実行条件

- Python経由の導入を推奨。配布済み実行ファイル、Termux、Arch、Dockerの導入方法もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install spotdl` で導入する。
2. `spotdl --download-ffmpeg` でFFmpegを導入する。
3. `spotdl --download-deno` でDenoを導入する。
4. `spotdl [urls]` の `[urls]` を対象のSpotify URLに置き換えて実行する。

## 変更履歴

- 2026-12-22: 初回登録
