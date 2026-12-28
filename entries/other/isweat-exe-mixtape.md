---
name: "Mixtape"
genre: "other"
url: "https://github.com/iSweat-exe/mixtape"
repo: "iSweat-exe/mixtape"
license: "GPL-3.0"
stars: 2
language: "Rust"
created: "2026-11-29"
updated: "2026-12-27"
forks: 0
open_issues: 10
commits_30d: 69
commit_cadence: "daily"
commits_90d: 75
size_kb: 18151
archived: false
flags: ["unverified"]
risk_notes: "元投稿はDeezerも再生サービスとして扱うように読めますが、READMEではDeezerは検索のみと記載されています。本文ではREADMEに合わせてください。READMEによるとmacOSとLinuxはWindowsよりテストが少なく、Windows/macOSの配布物は署名・公証されていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137203224763674693"]
fetched_at: "2026-12-28T02:36:19.290359+00:00"
---

# Mixtape

## 出来ること

- Spotify、YouTube Music、SoundCloudをひとつのアプリで検索し、ライブラリと再生キューをまとめて扱えます。SpotifyプレイリストはリンクまたはSpotifyのデータエクスポートから取り込めます。友人とプレイリストを共有し、所有者・編集者・閲覧者の権限を設定できます。同じ曲を各自のアカウントで同時に聴くセッションや、参加者の好みに基づいてキューを補充するグループラジオもREADMEに記載されています。Deezerは検索のみです。

## 目的・背景

- 複数の音楽サービスを使う人同士で、サービスをまたいでプレイリストを共有し、一緒に聴けるようにするアプリです。READMEでは、プレイリストは端末間で直接やりとりし、音声は転送しないと説明されています。Mixtapeアカウントは不要で、各自が利用する音楽サービスのアカウントを接続します。

## 依存関係

- READMEに記載されたサービス条件：Spotify再生にはPremiumが必要です。YouTube Musicはアカウントが必要です。SoundCloudはアプリケーションIDとシークレット、またはウェブサイトのクライアントIDが必要で、既定では無効です。Deezerは検索のみで、既定では無効です。READMEには実装依存関係の一覧はありません。

## 実行条件

- README記載の配布対象はWindows 10/11、Apple silicon搭載macOS、Linux（AppImageまたはDebian/Ubuntu向けdeb）、Android 8以降、iOS/iPadOS 14以降です。iOS版は未署名IPAで、AltStore、SideStore、Sideloadlyのいずれかで署名して導入します。Windowsが基準環境で、macOSとLinuxはテストが少ないとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubの最新リリースから対象OSのファイルを入手して導入します。アプリで表示名を設定し、Settings > Accountsから使う音楽サービスを接続して検索・再生します。SpotifyプレイリストはLibrary > Playlists > Import from Spotifyからリンクまたはエクスポートファイルで取り込みます。共有する場合はプレイリストのInviteでリンクを作成し、相手はJoin with a linkに貼り付けます。

## 変更履歴

- 2026-12-28: 初回登録
