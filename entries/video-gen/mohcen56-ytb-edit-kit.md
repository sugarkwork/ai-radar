---
name: "YTB Edit Kit"
genre: "video-gen"
url: "https://github.com/Mohcen56/ytb-edit-kit"
repo: "Mohcen56/ytb-edit-kit"
license: "MIT"
stars: 231
language: "Python"
created: "2026-11-18"
updated: "2026-12-12"
forks: 43
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 299
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/AKhomssi/status/2132994113536495944"]
fetched_at: "2026-12-17T05:26:17.904972+00:00"
---

# YTB Edit Kit

## 出来ること

- READMEでは、音声ナレーションとスクリーンショットや動画素材を渡し、発話に合わせて編集するツール群として説明されている。各ショットの静止画で構成を確認・修正してからHyperFramesでレンダリングし、生成フレームと音声を確認する手順が記載されている。字幕ファイル（SRT・ASS）の生成にも対応するとREADMEにある。これらはREADME上の説明であり、独立した動作確認ではない。

## 目的・背景

- READMEでは、Claude Code、Codex、Antigravityなどのコーディングエージェントを使い、音声に合わせた動画編集をコード上で行うことを目的としている。

## 依存関係

- README記載の前提はPython 3.10以上、FFmpeg、Claude Code・Codex・Antigravityのいずれか、および別途セットアップするHyperFrames。リポジトリ取得後に `pip install -r requirements.txt` を実行する。

## 実行条件

- README記載の開始手順は、リポジトリをクローンして依存関係を導入し、対象エージェントでフォルダを開くこと。Antigravityでは先に `GEMINI.md` を読むよう指示する。最初に `build my design system` と依頼し、編集時は音声と素材を渡して `edit this video` と依頼する。手動実行の場合はREADME記載のPythonスクリプトで音声処理、ビルド、ストーリーボード生成を行い、HyperFramesでレンダリングする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上、FFmpeg、対応するコーディングエージェント、HyperFramesを用意する。2. `git clone https://github.com/Mohcen56/ytb-edit-kit`、`cd ytb-edit-kit`、`pip install -r requirements.txt` を実行する。3. リポジトリをエージェントで開き、`build my design system` と依頼する。4. 音声と素材を用意して `edit this video` と依頼し、ストーリーボードを確認して修正を伝える。手順と期待される出力はREADMEの記載に基づく。

## 変更履歴

- 2026-12-17: 初回登録
