---
name: "AetherPlayer"
genre: "link-service"
url: "https://github.com/Tonyyyl1/Macos-video-player"
repo: "Tonyyyl1/Macos-video-player"
license: "LGPL-3.0"
stars: 2
language: "Swift"
created: "2026-08-17"
updated: "2026-10-16"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 34827
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Leviwoyun/status/2132402102869577834"]
fetched_at: "2026-12-26T17:54:46.548637+00:00"
---

# AetherPlayer

## 出来ること

- READMEによると、動画・音声ファイルの再生、音声／字幕トラックの切り替え、タイムライン上でのライブサムネイルプレビュー、フル解像度でのフレーム保存に対応。macOSではFFmpeg経由の再生、DVD-Video／Blu-rayの復号済みISOのタイトル・チャプター選択なども記載。iOS/iPadOS版はローカルファイルまたはHTTP(S) URLを開ける。

## 目的・背景

- macOSおよびiOS/iPadOS向けのネイティブメディアプレーヤー。READMEでは、AetherEngineを再生コアとして利用し、本リポジトリを各OS向けアプリのシェルと説明している。

## 依存関係

- READMEのビルド手順にはXcodeGenのインストールとXcodeビルドが記載されている。再生コアは別プロジェクトのAetherEngineを利用するとREADMEに記載。

## 実行条件

- README記載の最低要件はmacOS 14.0以降（Apple Silicon／Intelのユニバーサルバイナリ）およびiOS/iPadOS 17.0以降。macOSの配布版はReleaseページのDMG、iOS/iPadOSはTestFlightまたはソースからのビルドと案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSはREADME記載のReleasesページからDMGを入手し、AetherPlayerをApplicationsフォルダへ移して起動する。ソースからビルドする場合はXcodeGenを用意して `xcodegen generate` を実行し、README記載の `xcodebuild` コマンドで対象schemeをビルドする。

## 変更履歴

- 2026-12-26: 初回登録
