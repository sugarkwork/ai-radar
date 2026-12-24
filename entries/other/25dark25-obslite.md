---
name: "Obs Lite"
genre: "other"
url: "https://github.com/25Dark25/ObsLite"
flags: ["unverified"]
risk_notes: "Windowsの約200 MB・CPU約1.5%は、Intel Core i7-13620H搭載機でQuick Syncを使い、ウィンドウを開いて録画した場合のREADME記載値。実際の値は環境により異なる。READMEではセキュリティ監査・独立コードレビューは未実施とされている。"
repo: "25Dark25/ObsLite"
stars: 698
forks: 57
open_issues: 4
size_kb: 31908
language: "Rust"
created: "2026-10-16"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135715619018514477"]
fetched_at: "2026-12-24T04:47:37.438396+00:00"
---

# Obs Lite

## 出来ること

- Windows・Linux向けの画面録画ツール。画面またはウィンドウ、デスクトップ音声、マイクを録画でき、リプレイバッファ、マイクのノイズ抑制、ウェブカメラ1台、録画領域の指定に対応する。READMEでは録画形式をMP4内のH.264＋AACとしている。配信、プラグイン、ブラウザーソースには対応しない。

## 目的・背景

- READMEでは、録画に機能を絞ったOBS Studioの小型代替として説明されている。OBS Projectとは独立したプロジェクトで、OBSのコードは含まないと明記されている。

## 依存関係

- WindowsではGPUと動作するドライバーを使用し、利用可能ならハードウェアH.264エンコーダーを使う。利用できない場合はソフトウェアエンコーダーに切り替わる。Linux版はFlatpakとPipeWireが必要。

## 実行条件

- Windows 10 version 2004以降またはWindows 11。LinuxはFlatpak、PipeWireに加え、画面共有ポータル対応デスクトップまたはX11セッションが必要。macOS 14以降は実験的で、ソースからのビルドのみ。READMEはWindows・Linuxでのテスト範囲も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのReleasesからOSに合う配布物を取得する。WindowsはMSIインストーラーまたはportable ZIPを使い、LinuxはFlatpakをユーザー単位でインストールする。起動後、Start RecordingまたはCtrl+Alt+Rで録画を開始する。既定ではメインディスプレイとデスクトップ音声を60 fpsでVideosフォルダーに録画し、マイクはAudio Mixerで有効にする。

## 変更履歴

- 2026-12-24: 初回登録
