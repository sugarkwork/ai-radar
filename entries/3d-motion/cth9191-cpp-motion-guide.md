---
name: "C++ Motion Guide"
genre: "3d-motion"
url: "https://github.com/cth9191/cpp-motion-guide"
repo: "cth9191/cpp-motion-guide"
license: "MIT"
stars: 450
language: "C++"
created: "2026-12-13"
updated: "2026-12-14"
forks: 58
open_issues: 3
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 2219
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2136040463203278851"]
fetched_at: "2026-12-24T10:45:23.555622+00:00"
---

# C++ Motion Guide

## 出来ること

- カメラ移動やカットをAI動画生成の前にテストし、ローカルで無音の1080p MP4を出力する。MacではMetalを既定で使用し、利用できない場合は理由を表示してCPUで再試行する。Windows x64ではDirect3D 11 GPUで描画するとREADMEに記載。動画モデルへタイミング用MP4と見た目用の静止画を渡す使い方も案内されている。

## 目的・背景

- READMEによると、AI動画生成のクレジットを使う前にカメラ移動やカットを確認するためのガイド。ローカルのデモはAPIキー、サブスクリプション、クレジットなしで実行できると記載されている。

## 依存関係

- READMEはセットアップ資料に依存ツールの案内があるとしているが、添付されたREADME本文だけでは依存ツール名・バージョンを確認できない。

## 実行条件

- Mac（Apple Silicon・Intel）またはWindows x64。READMEに記載された起動例は、Macが `python3 mac_guide.py --check` の後に `python3 mac_guide.py alpine`、Windowsが `python doctor.py` の後に `python guide.py alpine`。ツールが不足している場合のセットアップ先も案内される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ZIPを取得・展開して、`guide.py` のあるフォルダをターミナルで開く。Macは `python3 mac_guide.py --check`、続けて `python3 mac_guide.py alpine`。Windowsは `python doctor.py`、続けて `python guide.py alpine`。生成物は `renders/alpine/alpine-guide.mp4` とREADMEに記載。独自の映像はショットリストを用意し、コーディングアシスタントでリポジトリの指示に従って新しいフィルムフォルダを作成・編集する。

## 変更履歴

- 2026-12-24: 初回登録
