---
name: "VideoHighlighter"
genre: "other"
url: "https://github.com/Aseiel/VideoHighlighter"
repo: "Aseiel/VideoHighlighter"
license: "AGPL-3.0"
stars: 562
language: "Python"
created: "2025-09-19"
updated: "2026-12-23"
forks: 81
open_issues: 2
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 247579
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124137001859313979"]
fetched_at: "2026-12-26T14:09:55.902344+00:00"
---

# VideoHighlighter

## 出来ること

- ローカルのデスクトップアプリで動画を解析し、シーン、動き、音声、物体、動作、文字起こしなどの信号から見どころを採点します。信号ごとの点数や検出内容をタイムラインとレポートで確認でき、ハイライト動画と個別クリップを書き出せます。READMEでは、長時間動画のハイライト抽出、チャプターや字幕の作成などの用途も案内されています。

## 目的・背景

- アップロードせずに手元の映像から重要な場面を見つけ、選定理由を確認して編集結果を書き出すためのツールです。READMEによると、基本の解析パイプラインにはAPIキーが不要です。

## 依存関係

- ソースから実行する場合、READMEは `pip install -r requirements.txt` で依存関係を導入する手順を示しています。FFmpegは同梱とされています。コンテナまたは最小構成のシステムではQtのシステムライブラリが必要になる場合があります。

## 実行条件

- READMEにはWindows、macOS、Linux対応とあります。Linuxまたはソースからの実行手順は `pip install -r requirements.txt && python main.py` です。GPUはIntel、AMD、NVIDIAに対応するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビルド済み版はGitHub Releasesから取得します。Windowsはセットアップ実行ファイル、macOSはDMGをApplicationsへ移動して起動時に隔離属性を解除する手順、Linuxまたはソース実行は `pip install -r requirements.txt && python main.py` がREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録
