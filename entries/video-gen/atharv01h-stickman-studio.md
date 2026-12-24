---
name: "Stickman Studio"
genre: "video-gen"
url: "https://github.com/atharv01h/Stickman-Studio"
repo: "atharv01h/Stickman-Studio"
license: "MIT"
stars: 79
language: "Python"
created: "2026-11-11"
updated: "2026-12-22"
forks: 18
open_issues: 1
commits_30d: 21
commit_cadence: "daily"
commits_90d: 34
size_kb: 12452
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindowsインストーラーは署名されていません。配布ページのSHA-256チェックサムと照合する手順が案内されています。初回セットアップにはインターネット接続が必要です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2133876176171208994"]
fetched_at: "2026-12-24T05:18:39.570199+00:00"
---

# Stickman Studio

## 出来ること

- スクリプトやシーンを編集し、棒人間アニメーション、ナレーション、字幕を組み合わせてMP4を書き出すWindows向け動画エディタです。ストーリーボードと13トラックのタイムラインで動きやタイミングを調整できます。MovingとIllustrated (CIS) のスタイルを備え、音声の持ち込み、字幕ファイル、PNGシーケンス、透過WebMなどにも対応するとREADMEに記載されています。

## 目的・背景

- スクリプトから棒人間アニメーション動画を作成し、PC上で編集・書き出しするためのツールです。プロジェクトはPC内に保存され、導入後はアカウントやAPIキーなしでオフライン作業が可能とREADMEは説明しています。

## 依存関係

- インストーラーにはPythonランタイムが含まれます。プロファイルによりFFmpeg/FFprobe、Kokoro音声モデル、MiniLM、Piper音声などを追加ダウンロードします。ローカルAIによるシーン指示・Copilot編集には別途GGUFモデルが必要です。

## 実行条件

- README記載の対象環境はWindows 10または11の64-bit版です。推奨メモリは8 GBで、4 GB環境ではLightweightプロファイルと720pを推奨しています。CPUで動画を書き出せます。初回セットアップにはインターネット接続が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows x64インストーラーを取得し、READMEの案内に従ってSHA-256チェックサムを照合してからインストールします。起動後、Movingを選び、ナレーションスクリプトと画面比率・音声を設定します。Fast Previewで確認し、Storyboardでシーンを調整して保存後、Generate Videoで書き出します。

## 変更履歴

- 2026-12-24: 初回登録
