---
name: "ytDownloader"
genre: "other"
url: "https://github.com/aandrew-me/ytDownloader"
repo: "aandrew-me/ytDownloader"
license: "GPL-3.0"
stars: 10768
language: "JavaScript"
created: "2022-07-25"
updated: "2026-11-27"
forks: 948
open_issues: 9
commits_30d: 30
commit_cadence: "daily"
commits_90d: 50
size_kb: 5763
archived: false
flags: ["unverified"]
risk_notes: "「数百サイト対応」「高速」「トラッカーや広告なし」はREADMEでの配布者の説明であり、独立確認はしていない。macOS版は署名されておらず、READMEはyt-dlpの別途インストールを案内している。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120097131595956628"]
fetched_at: "2026-11-28T09:40:39.830065+00:00"
---

# ytDownloader

## 出来ること

- READMEによると、YouTube、Facebook、Instagram、TikTok、Twitterなど多数のサイトから動画・音声をダウンロードできるGUIアプリ。プレイリスト、字幕、範囲指定、ハードウェアアクセラレーション対応の動画圧縮、複数テーマを掲げ、Linux・Windows・macOS向けの配布方法を案内している。対応サイト数や速度などの説明は配布者の主張で、独立確認はしていない。

## 目的・背景

- 動画・音声のダウンロードをGUIから行うためのアプリ。READMEはyt-dlp、Electron、ffmpeg、Node.jsを使用技術として挙げている。

## 依存関係

- README記載の使用技術はyt-dlp、Electron、ffmpeg、Node.js。ソースから実行する場合はNode.jsとnpmが必要で、ffmpegをプロジェクトのルートに配置する手順が示されている。macOSではyt-dlpをHomebrewで別途インストールする案内がある。

## 実行条件

- Linux向けにFlatpak、AppImage、Snap、Windows向けにMicrosoft Store、インストーラー、Chocolatey、Scoop、Winget、macOS向けにdmgの配布案内がある。macOS版は署名されていないため、READMEは隔離属性を削除するコマンドとyt-dlpのHomebrewインストールを案内している。ソースからの起動にはNode.jsとnpm、ffmpegが必要。

対応言語: アプリUIのローカライズ言語としてREADMEに記載: Arabic、Basque、Bengali、English、Chinese Simplified、Chinese Traditional、Finnish、Hindi、French、Nepali、German、Greek、Hungarian、Italian、Japanese、Persian、Polish、Portuguese (Brazil)、Russian、Spanish、Turkish、Ukrainian、Vietnamese。動画・音声処理機能の入力・出力言語対応を示す記載ではない。（出典: https://github.com/aandrew-me/ytDownloader）
日本語対応: UIローカライズは日本語対応。ダウンロード対象コンテンツの字幕・音声など、機能別の日本語対応はREADMEからは不明。（出典: https://github.com/aandrew-me/ytDownloader）

## 最短手順

- ソースから試す場合は、README記載の `git clone https://github.com/aandrew-me/ytDownloader.git`、`cd ytDownloader`、`npm i` を実行し、ffmpegをプロジェクトのルートに配置して `npm start` で起動する。READMEは、対応プロセッサ等の条件によりffmpegの入手方法が異なると説明している。

## 変更履歴

- 2026-12-04: 初回登録
