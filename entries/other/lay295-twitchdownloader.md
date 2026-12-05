---
name: "TwitchDownloader"
genre: "other"
url: "https://github.com/lay295/TwitchDownloader"
repo: "lay295/TwitchDownloader"
license: "MIT"
stars: 4132
language: "C#"
created: "2019-08-26"
updated: "2026-11-15"
forks: 371
open_issues: 286
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 43201
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ViceCityAI/status/2124639061365444762"]
fetched_at: "2026-11-23T01:50:56.080318+00:00"
---

# TwitchDownloader

> 出典の確認日時: 2026-11-23 01:50 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- TwitchのVODとクリップをダウンロードできます。VOD・クリップのチャットをJSON、HTML、テキスト形式で保存し、JSONチャットを使って絵文字や各種エモートを含むチャット動画をレンダリングできます。CLIはWindows、Linux、macOSに対応するとREADMEに記載されています。

## 目的・背景

- Twitchの動画・チャットの保存や、チャットを動画としてレンダリングするためのツールです。CLIは外部スクリプトからの動画処理自動化にも利用できます。

## 依存関係

- ソースからビルドする場合は.NET 10.0.x SDKが必要です。READMEのLinux手順ではfontconfigとlibfontconfig1が必要とされ、動画処理にはFFmpegを用意する手順が示されています。

## 実行条件

- CLIはWindows、Linux、macOS向けと記載されています。macOSではIntel Macのみテスト済みとの注記があります。GUIはWindows WPF版です。Linuxではディストリビューションによって追加フォントが必要になる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順では、ReleasesからCLIを入手して展開し、FFmpegを用意してから `TwitchDownloaderCLI.exe videodownload --id <vod-id-here> -o out.mp4` を実行します。Linux・macOSの手順とビルド手順もREADMEにあります。

## 変更履歴

- 2026-12-05: 初回登録
