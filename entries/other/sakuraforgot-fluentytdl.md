---
name: "FluentYTDL"
genre: "other"
url: "https://github.com/SakuraForgot/FluentYTDL"
repo: "SakuraForgot/FluentYTDL"
license: "GPL-3.0"
stars: 473
language: "Python"
created: "2025-12-29"
updated: "2026-11-09"
forks: 20
open_issues: 19
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 50
size_kb: 28497
archived: false
flags: ["unverified"]
risk_notes: "yt-dlp等の上流変更、サイトやアカウント・地域制限により取得・ダウンロードへ影響する場合がある。READMEは公式配布をGitHub Releasesに限定すると記載。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/bkdgiffug/status/2121047392719892765"]
fetched_at: "2026-12-09T01:39:04.364873+00:00"
---

# FluentYTDL

## 出来ること

- yt-dlpとFFmpegを連携するWindows向けデスクトップアプリ。READMEによると、YouTubeの動画・Shorts・ライブ/動画URL・プレイリスト・チャンネル、字幕、カバー画像、VRワークフロー、およびXの個別投稿URLに対応する。解像度・コンテナ・コーデック・音声言語の選択、タスクキュー、字幕とカバーの取得、動画の範囲指定、FFmpegによる多重化・変換などを提供する。

## 目的・背景

- コマンドラインオプションを手作業で組み立てず、リンク解析、形式選択、タスク管理、ダウンロード後処理を案内付きのデスクトップ操作で行えるようにする。

## 依存関係

- README記載の構成はPySide6、PySide6-Fluent-Widgets、yt-dlp、FFmpeg。外部コンポーネントとしてDeno、POT、AtomicParsleyも設定画面から導入・更新できる。Python依存関係には外部コンポーネントが含まれない。

## 実行条件

- 64ビット版Windows 10/11。ソースから実行する場合はPython 3.12以降。YouTubeが最も広い機能範囲で、Xは個別投稿URLが対象。その他のyt-dlp対応サイトは製品の対応範囲外。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/SakuraForgot/FluentYTDL.git`、`cd FluentYTDL`、`uv sync --locked --extra dev --extra build`、`uv run python main.py`。別手段として仮想環境で`pip install -e ".[dev]"`後に`python main.py`を実行する。実行前に設定画面のComponentsから必要な外部ツールを導入・更新する。

## 変更履歴

- 2026-12-09: 初回登録
