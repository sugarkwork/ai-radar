---
name: "Agent Video Toolkit"
genre: "coding-agent"
url: "https://github.com/digitalsamba/agent-video-toolkit"
repo: "digitalsamba/agent-video-toolkit"
license: "MIT"
stars: 3194
language: "Python"
created: "2025-12-09"
updated: "2026-12-25"
forks: 556
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 84419
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xClaudAI/status/2125267294783680939"]
fetched_at: "2026-12-28T06:04:06.667069+00:00"
---

# Agent Video Toolkit

## 出来ること

- Claude Code、Codex、Kiro CLI、OpenCodeで、テンプレートまたは文章の指示から動画を制作するツールキット。スクリプト、音声、画像、レンダリングなどを扱い、ナレーション、音楽、画像・動画生成、字幕、音量や映像のチェック、縦型動画への編集、YouTube公開用ツールを含む。Blenderによる3D制作にも対応し、Blenderは任意機能。

## 目的・背景

- 動画制作のテンプレート、スキル、ツールをエージェントが利用できる形でまとめ、制作で得た方法をドキュメントに加えて再利用する構成。作者は、製品デモ、解説、プレゼンテーションなどの動画制作に使う再利用可能なツールキットとして説明している。

## 依存関係

- READMEのQuick StartではNode.js 22以上（24 LTS推奨）とClaude Codeを要件としている。AIツールにはuvを推奨し、Python 3.10以上を利用。FFmpegは任意。AI音声・画像・音楽などは自身のクラウドGPUアカウントに配置して利用する構成も説明されている。

## 実行条件

- READMEの手順は、リポジトリをcloneしてディレクトリへ移動し、必要に応じて`uv sync`を実行してからClaude Codeを起動する。Claude Code内で`/setup`を実行してクラウドGPU、ファイル転送、音声設定を行い、`/video`で動画制作を開始する。AIやAPIキーなしで試す場合の例として、`examples/hello-world`で`npm install`と`npm run render`を実行する方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/digitalsamba/agent-video-toolkit.git`を実行。2. `cd agent-video-toolkit`で移動。3. 任意で`uv sync`を実行。4. `claude`を起動。5. `/setup`で設定し、`/video`で動画を作成する。

## 変更履歴

- 2026-12-28: 初回登録
