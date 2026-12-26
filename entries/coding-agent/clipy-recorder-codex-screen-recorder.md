---
name: "Codex Screen Recorder"
genre: "coding-agent"
url: "https://github.com/clipy-recorder/codex-screen-recorder"
repo: "clipy-recorder/codex-screen-recorder"
license: "Apache-2.0"
stars: 900
language: "PowerShell"
created: "2026-12-06"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 339
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2133121331910816214"]
fetched_at: "2026-12-26T03:48:52.744991+00:00"
---

# Codex Screen Recorder

## 出来ること

- READMEによると、Codex CLIからClipyアプリ経由で画面を録画し、Clipyの共有リンクまたはローカルの録画ファイルを読み込める。また、YouTube・Loom動画を参照として渡したり、Clipyライブラリ内の録画を検索したりできる。画面録画の開始はMacまたはWindows PCでClipyアプリを使う手順が記載されている。

## 目的・背景

- クリックを重ねて再現する不具合や、見た目・操作フローの説明を録画でCodexに伝えるためのセットアップ用リポジトリ。READMEでは、録画をAREC形式にし、タイムスタンプ付き文字起こし、重要な場面、スクリーンショットへのリンクをCodexに読ませる構成を説明している。

## 依存関係

- 通常のセットアップではNode.js 18.17以降、Codex CLI、Clipy CLIのセットアップ、Clipyアカウントへのサインインが必要とREADMEに記載。画面録画にはMacまたはPC上のClipyアプリも必要。skill-only手順ではサインインとMCP serverの登録を省略できると説明されている。

## 実行条件

- README記載のインストール手順はmacOS・Linux・WSL向けのシェルスクリプトとWindows向けPowerShell。セットアップ後は新しいCodexセッションを開始する。skill-only構成では公開Clipyリンクやローカルの.arecファイルを扱えるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのOS別インストーラーを実行し、新しいCodexセッションを開始する。通常構成ではClipy CLIがサインイン、Codex用skillの配置、Clipy MCP serverの登録を行う。画面録画を使う場合はClipyアプリを起動し、Codexに録画を依頼する。READMEはインストーラーを実行する前に内容を読むよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
