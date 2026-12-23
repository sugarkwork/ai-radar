---
name: "Video GIF Studio"
genre: "coding-agent"
url: "https://github.com/miles990/video-gif-studio"
repo: "miles990/video-gif-studio"
license: "MIT"
stars: 16
forks: 0
open_issues: 0
size_kb: 274616
language: "Python"
created: "2026-09-09"
updated: "2026-12-05"
archived: false
commits_30d: 12
commits_90d: 100
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122978121838457000"]
fetched_at: "2026-12-23T21:09:04.257972+00:00"
---

# Video GIF Studio

## 出来ること

- 既存動画や生成済みクリップから、透明GIF、APNG、MP4、スプライトシートを作るCLIと、Codex／Claude Code向けskill。READMEでは、絵コンテ・動き・タイミングの計画、音楽のビート分析、ローカル動画編集、ピクセルアート出力、品質レポート作成も説明している。作者の説明では複雑な結果にレビューや調整が必要な場合がある。

## 目的・背景

- AIアニメーション、透明GIF、ゲーム用スプライト、動画編集の作業を、単独のCLIまたはコーディングエージェント向けskillで扱うことを目的としている。READMEには、既存メディアのローカル処理はアカウント不要・$0、Grok／falを使う生成工程は任意で、各サービスのアカウントまたはクレジットが必要とある。

## 依存関係

- GIF／APNG／連番RGBA PNGのQAにはNumPyとPillowが必要。MP4／音声処理ではFFmpeg／ffprobeランタイムを使い、README記載の環境変数または`python scripts/media_runtime.py --install`で指定・導入できる。QAスクリプトは依存関係を自動ダウンロードしない。

## 実行条件

- Pythonで実行する。インストールは`python scripts/install.py --target codex`または`--target claude`。CLIはインストール済みskillディレクトリから、その`.venv/bin/python`を使って`python scripts/vgs.py make <video> --out <new-dir>`を実行する手順がREADMEにある。`--skip-deps`を指定した場合はskill登録だけでランタイムは未準備となり、依存関係なしにすぐ実行できる状態ではない。既存メディアの処理はローカルで行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python scripts/install.py --target codex`（Claude Codeでは`--target claude`）でskillをインストールする。2. インストール済みskillディレクトリから`python scripts/vgs.py make <video> --out <new-dir>`を実行する。3. READMEの説明では、出力先には新しい空ディレクトリを使う。生成APIを使わない既存メディアのローカル処理例が掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
