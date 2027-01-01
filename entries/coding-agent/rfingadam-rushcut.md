---
name: "Rushcut MCP"
genre: "coding-agent"
url: "https://github.com/RFingAdam/rushcut"
repo: "RFingAdam/rushcut"
license: "AGPL-3.0"
stars: 2
language: "Python"
created: "2026-11-01"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 71
size_kb: 1975
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2139070953711886376"]
fetched_at: "2027-01-01T22:22:14.153074+00:00"
---

# Rushcut MCP

## 出来ること

- READMEでは、stdio MCPサーバーとして動画編集ツールをエージェントに提供すると説明されています。FFmpegでのヘッドレス編集、対応するVEGAS ProまたはDaVinci Resolveの操作、OTIO・FCPXML・MLT形式などのタイムライン入出力が記載されています。機能の実装範囲はバックエンドごとに異なります。

## 目的・背景

- 動画素材を入力して編集・レンダリングし、プロファイルによる品質チェックや編集結果の修正を行うためのプロジェクトです。READMEでは、編集計画からレンダリング、字幕・音声処理、品質ゲートまでを一連の実行フローとして説明しています。

## 依存関係

- Python 3.11以降。FFmpegバックエンドではffmpegとffprobeがPATH上に必要です。VEGASバックエンドはWindowsとライセンス済みVEGAS Pro 22以降、ResolveバックエンドはDaVinci Resolve Studio 21.1以降とローカル外部スクリプト設定が必要です。

## 実行条件

- パッケージはPyPIでは未提供とREADMEに記載されています。リポジトリをcloneし、serverディレクトリで仮想環境を作成してpip install -e .を実行します。初回利用例ではDIRECTOR_EDITOR=ffmpegを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのquickstartに従い、リポジトリをcloneしてserverディレクトリへ移動し、Python仮想環境を作成・有効化してpip install -e .を実行します。動画を編集する例はrushcut run input.mp4 --profile vlog_longformです。

## 変更履歴

- 2027-01-01: 初回登録
