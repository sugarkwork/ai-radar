---
name: "Claude Code Video Toolkit"
genre: "video-gen"
url: "https://github.com/digitalsamba/claude-code-video-toolkit"
repo: "digitalsamba/claude-code-video-toolkit"
stars: 2737
forks: 479
open_issues: 4
size_kb: 82802
language: "Python"
created: "2025-12-09"
updated: "2026-11-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/JackyPengcnm/status/2125134086201115098"]
fetched_at: "2026-11-24T09:35:23.757826+00:00"
---

# Claude Code Video Toolkit

> 出典の確認日時: 2026-11-24 09:34 UTC ～ 2026-11-24 09:35 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeを使って、スプリントレビュー、製品デモ、リリースノート、解説動画などを制作するためのテンプレート、スキル、ツールを提供します。READMEでは、音声、画像、音楽、字幕、音量・映像チェック、縦型動画への編集、YouTube公開などの機能を紹介しています。

## 目的・背景

- 作者は、Claude Codeを使った解説動画の自動制作を目指す再利用可能なツールキットとして説明しています。作者によれば、主な自身の用途はAIモバイル開発部門のスプリントレビュー動画制作です。

## 依存関係

- Node.js 22以降とClaude Codeが必要です。AIツールを使う場合はuvが推奨され、READMEはuv syncでロックファイルからPython依存関係をインストールする手順を示しています。FFmpegは任意です。AI音声・画像・音楽などは、自分のクラウドGPUアカウントにモデルをデプロイして利用する構成が案内されています。

## 実行条件

- READMEによると、Claude Code内で/setupを実行してクラウドGPU、ストレージ、音声を設定し、/videoで制作を開始します。AIサービスを設定せずに試す場合は、examples/hello-worldでnpm install、npm run renderを実行する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、git clone https://github.com/digitalsamba/claude-code-video-toolkit.git、cd claude-code-video-toolkit、uv sync（任意）、claudeの順です。その後Claude Code内で/setup、/videoを実行します。

## 変更履歴

- 2026-12-05: 初回登録
