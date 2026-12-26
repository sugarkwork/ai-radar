---
name: "Media Downloader"
genre: "other"
url: "https://github.com/pixel-point/media-downloader"
repo: "pixel-point/media-downloader"
license: "unknown"
stars: 1228
language: "Swift"
created: "2026-05-06"
updated: "2026-05-07"
forks: 66
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 908
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能は作者の説明であり、実機での動作は未確認。対応サイトはインストールされているyt-dlpのバージョンに依存する。リポジトリのライセンスはAPI上unknownで、READMEにも利用条件の記載を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132991344478191617"]
fetched_at: "2026-12-26T07:30:43.370076+00:00"
---

# Media Downloader

## 出来ること

- READMEによると、yt-dlpが対応するサイトから動画をダウンロードし、可能な場合はH.264/AACのMP4に変換・結合できる。完了ファイルのコピー、保存先の指定、ダウンロード履歴の参照、Finderでの表示、動画のトリミングにも対応すると説明されている。

## 目的・背景

- macOS向けの動画ダウンローダー。READMEでは、URLを貼り付けて操作できるネイティブアプリとして紹介されている。

## 依存関係

- READMEのローカル開発要件ではyt-dlpとffmpegを使用する。yt-dlpはメディア取得、ffmpegは動画の結合・変換・トリミング・書き出しに使うと説明されている。

## 実行条件

- ソースからローカル開発する場合の要件はmacOS 14以降、Xcode Command Line ToolsまたはXcode（Swift 5.9以降）、yt-dlp、ffmpeg。READMEにはリリースDMGの配布リンクもあるが、ここではインストールや実行を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカル開発手順：Homebrewで`yt-dlp`と`ffmpeg`をインストールし、リポジトリのルートで`./script/build_and_run.sh`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
