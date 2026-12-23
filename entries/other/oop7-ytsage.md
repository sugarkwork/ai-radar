---
name: "YTSage"
genre: "other"
url: "https://github.com/oop7/YTSage"
flags: ["unverified"]
risk_notes: "macOSの配布済みインストーラーはApple Silicon向け。Intel MacではPython版を案内している。投稿にある無制限利用とCookieの具体的なインポート方法は提供READMEの範囲では確認できない。"
repo: "oop7/YTSage"
stars: 4795
forks: 340
open_issues: 10
size_kb: 18380
language: "Python"
created: "2024-11-29"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 61
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/bkdgiffug/status/2123001267555565695"]
fetched_at: "2026-12-23T22:08:32.169669+00:00"
---

# YTSage

## 出来ること

- READMEによると、PySide6の画面から動画・音声・字幕を取得できる。プレイリスト選択、字幕の結合、音声形式変換、SponsorBlock連携、Cookieベースのログインに対応。Generic Modeでは他のyt-dlp対応サイトも対象にできる。

## 目的・背景

- YouTubeのダウンロードとメディア処理をGUIから操作するためのツール。READMEはMITライセンスを表示している。

## 依存関係

- Python経由の導入にはPython 3.11以上が必要。GUIにはPySide6を使用。READMEにはFFmpeg、yt-dlp、Denoの検出機能が記載されている。WindowsにはFFmpeg同梱版もある。

## 実行条件

- Windows、macOS、Linux向けの導入方法がある。macOSの配布済みアプリはApple Silicon向け。Intel MacではPython経由で導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式 Releases からOSに合う配布物を選ぶ。WindowsではEXEを起動してセットアップを進める。macOSではDMGを開きアプリをApplicationsへ移動する。LinuxのAppImageでは `chmod +x YTSage-*.AppImage` の後に `./YTSage-*.AppImage` を実行する。Python 3.11以上の環境では `pip install --pre ytsage` で導入し、`ytsage` で起動する。

## 変更履歴

- 2026-12-23: 初回登録
