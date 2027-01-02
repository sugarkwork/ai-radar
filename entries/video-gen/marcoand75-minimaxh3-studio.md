---
name: "MiniMax H3 Studio"
genre: "video-gen"
url: "https://github.com/marcoand75/MinimaxH3-Studio"
repo: "marcoand75/MinimaxH3-Studio"
license: "MIT"
stars: 14
language: "HTML"
created: "2026-12-05"
updated: "2026-12-30"
forks: 1
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10207
archived: false
flags: ["unverified"]
risk_notes: "元投稿のComfyUIバックエンド、最大9枚の参考画像、5秒生成、推奨8GB VRAMという主張はREADMEで確認できません。READMEはNVIDIA 8GB VRAMを推奨としています。モデルごとの利用条件は個別確認が必要です。README記載の機能・性能は独立実測されていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dhonglangll/status/2138957083517039043"]
fetched_at: "2027-01-02T00:16:27.410132+00:00"
---

# MiniMax H3 Studio

## 出来ること

- 写真や文章から、音声・音楽・効果音を含む動画を生成するデスクトップアプリ。READMEは最大9枚の写真を使うシーン作成、アバターの発話、縦型動画、商品紹介、画像列からの動画化、Character Swapなどを機能として案内しています。スタイル、カメラ動作、照明、音声、1〜15秒の長さを選択でき、14種類のプリセットがあります。プロジェクト、生成履歴、ジョブキュー、生成中のプレビュー、メモリ使用量表示にも対応すると説明されています。

## 目的・背景

- 写真やアイデアから動画を作るためのローカル向け作業環境としてREADMEで紹介されています。画像・文章・動画はPC上で処理・保存され、インストール後はインターネット接続なしでも生成できると作者は説明しています。

## 依存関係

- Python 3.12または3.13が必要です。Intel ArcではPython 3.13を使用します。動画エンジンとAIモデルは別途ダウンロードし、数十GBのディスク容量が必要とREADMEに記載されています。既存のモデルがある場合はその場所から利用できます。任意のAIアシスタントはOllama、LM Studio、または選択したオンラインサービスを利用できます。

## 実行条件

- 主な対象環境はWindows 10/11とNVIDIA GPUで、VRAM 8GBを推奨。Linux x86_64とNVIDIA、およびWindows 11とIntel Arc Bシリーズは実験的対応で、READMEは実機での確認が必要、Intel Arcは実機未検証としています。macOS対応はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.12または3.13をインストールする（Intel Arcは3.13）。2. GitHub Releasesからportableパッケージを取得して展開する。3. 展開先でPowerShellを開き、`powershell -ExecutionPolicy Bypass -File setup\Setup.ps1`を実行する。4. `start.bat`を起動して案内に従う。Linuxは`./setup/setup.sh`、続けて`./start.sh`を実行し、Intel Arcではセットアップに`-Gpu intel`を付けます。

## 変更履歴

- 2027-01-02: 初回登録
