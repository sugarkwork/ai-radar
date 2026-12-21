---
name: "SadTalker"
genre: "video-gen"
url: "https://github.com/OpenTalker/SadTalker"
repo: "OpenTalker/SadTalker"
license: "unknown"
stars: 14259
language: "Python"
created: "2022-11-23"
updated: "2024-06-26"
forks: 2732
open_issues: 679
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 94371
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2134597183051628928"]
fetched_at: "2026-12-21T01:11:57.955922+00:00"
---

# SadTalker

## 出来ること

- 公式READMEは、静止画1枚と音声からトーキングヘッド動画を生成する用途を掲げています。READMEのTL;DRには “single portrait image + audio = talking head video” とあります。投稿が述べるExpNetによる表情係数推定やPoseVAEによる頭部動作生成の詳しい説明は、提供されたREADME本文では確認できません。

## 目的・背景

- 静止画の人物・キャラクターに音声に合わせた顔の動きを付け、トーキングヘッド動画を作成するプロジェクトです。READMEではCVPR 2023として紹介されています。

## 依存関係

- READMEのLinux/Unix手順ではAnaconda、Python 3.8、git、指定バージョンのPyTorch・torchvision・torchaudio（CUDA 11.3用）、ffmpeg、requirements.txtの依存関係を案内しています。Coqui TTSはGradioデモ向けの任意導入とされています。Windows手順ではPython 3.8、git、ffmpeg、チェックポイントとGFPGANモデルが必要と案内されています。

## 実行条件

- READMEはLinux/UnixとWindowsの導入方法を記載しています。Linux/Unixではconda環境を作成して依存関係を導入し、WindowsではPython 3.8、git、ffmpegを準備してリポジトリとモデルを取得し、start.batを通常ユーザーとして実行してGradio WebUIデモを起動する手順です。macOSについては別のインストール資料への案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsの場合、README記載の順にPython 3.8（PATH追加）、git、ffmpegを導入し、リポジトリをcloneします。チェックポイントとGFPGANモデルを取得後、start.batをエクスプローラーから通常ユーザーとして実行します。Linux/Unixの場合はREADMEにあるconda環境作成、Python 3.8環境、PyTorch等の導入、ffmpegとrequirements.txtのインストールを行います。ここでは手順の掲載を示しており、実機での実行確認はしていません。

## 変更履歴

- 2026-12-21: 初回登録
