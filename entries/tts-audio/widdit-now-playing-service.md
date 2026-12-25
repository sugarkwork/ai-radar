---
name: "Now Playing 2"
genre: "tts-audio"
url: "https://github.com/Widdit/now-playing-service"
flags: ["unverified"]
risk_notes: "READMEによると再生位置は通常、計算で推定するためシークを検出できない。UI Automationによる個別対応は网易云音乐と全民K歌。V2向けPRは受付停止中。"
repo: "Widdit/now-playing-service"
stars: 998
forks: 56
open_issues: 11
size_kb: 84122
language: "Java"
created: "2024-11-28"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 37
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123616070510489778"]
fetched_at: "2026-12-25T08:04:16.253500+00:00"
---

# Now Playing 2

## 出来ること

- READMEによると、曲名・歌手・ジャケット・再生時間・進捗を表示し、配信ソフトが読み取れる曲情報ファイルを生成する。表示テンプレートのカスタマイズやAPIを使った独自フロントエンドの作成にも対応する。20以上の音楽プラットフォームを挙げている。

## 目的・背景

- ライブ配信やデスクトップで再生中の曲情報を表示するツール。このリポジトリはバックエンドで、フロントエンドは別リポジトリにある。

## 依存関係

- 開発手順ではJDK 11とMavenを使用する。外部のC#プログラムにはdotnetの実行・発行手順が記載されている。統合パッケージの利用時に必要な追加ランタイムはREADMEでは不明。

## 実行条件

- 対応OSはWindows 10 / 11の64ビット。READMEはOBS、Streamlabsなどの配信ソフトを対応例として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releaseページから統合パッケージを取得して起動する。READMEでは設定不要と説明している。配信側では生成された曲情報ファイルを読み取る方法が案内されているが、具体的なファイルパスやOBSの設定手順はREADMEに記載されていない。

## 変更履歴

- 2026-12-25: 初回登録
