---
name: "Spec Kitty"
genre: "coding-agent"
url: "https://github.com/open-kitty/spec-kitty"
repo: "open-kitty/spec-kitty"
license: "MIT"
stars: 1800
language: "Python"
created: "2025-10-09"
updated: "2026-12-27"
forks: 214
open_issues: 666
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 363735
archived: false
flags: ["unverified"]
risk_notes: "READMEではmainが4.xのリリース候補系列で、4.0.0の安定版公開は未完了と記載。通常のバージョン指定なしのインストールは最新安定版を選び、4.xのconsolidateコマンドを含まない3.xになる場合がある。実機での動作は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131695705391788350"]
fetched_at: "2026-12-27T10:39:09.600119+00:00"
---

# Spec Kitty

## 出来ること

- 仕様・計画・タスクを作成し、作業パッケージの状態や受け入れ基準、レビュー、承認、マージをリポジトリ内で管理する。AIコーディングエージェントに作業を割り当て、git worktreeで実装を分離して並行作業できる。READMEはClaude Code、Codex、Cursor、Gemini、GitHub Copilot、Windsurf、OpenCodeなどとの連携を案内している。

## 目的・背景

- 要件や判断、受け入れ基準をコーディングセッション間で保ち、複数エージェントの作業境界とレビュー状態をGit上で追跡するためのCLI。READMEは、リポジトリを情報源とするローカル中心の仕様駆動開発ワークフローを掲げている。

## 依存関係

- Pythonパッケージとしてpipx、pip、uvによる導入手順を掲載。READMEによるとCLIの依存パッケージにはspec-kitty-eventsが含まれ、配布インデックスとPyPIから取得する。

## 実行条件

- READMEのバッジにPython 3.11+と記載。インストール手順はpipx、pip、uvに対応。README記載のmain系列は4.0.0rc9で、安定版公開前のリリース候補。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のpipxコマンド例：
```bash
pipx install --backend pip --pip-args="--pre --extra-index-url https://open-kitty.github.io/spec-kitty/simple/" spec-kitty-cli
```
READMEでは、プロジェクトで`spec-kitty upgrade`を実行して変更をコミットする手順も案内している。

## 変更履歴

- 2026-12-27: 初回登録
