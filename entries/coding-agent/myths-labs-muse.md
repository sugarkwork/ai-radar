---
name: "MUSE"
genre: "coding-agent"
url: "https://github.com/myths-labs/muse"
repo: "myths-labs/muse"
license: "MIT"
stars: 51
language: "Python"
created: "2026-03-12"
updated: "2026-12-25"
forks: 9
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 12
size_kb: 11908
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマーク数値と効果の記述はプロジェクト側の主張で、独立検証は確認できていない。投稿が述べる改善ログ・回帰検証・欠陥修正の受け入れループは、確認したREADME本文では確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137942218727961005"]
fetched_at: "2027-01-01T00:14:47.432076+00:00"
---

# MUSE

## 出来ること

- READMEはMUSEを、AIペアプログラミング向けのMarkdownベースのガバナンスシステムと説明している。ロール分離、永続メモリ、再利用可能なスキル、ロール間ディレクティブ、ダッシュボードを掲げ、対応クライアント向けのPythonランタイムも含む。README記載の対応ツールはClaude Code、OpenClaw、OpenCode、Cursor、Windsurf、Gemini CLI、Codex CLI、Copilot、Aider、Antigravity。

## 目的・背景

- READMEでは、長い会話でのコンテキスト制限やセッションをまたぐ知識の継続を課題として挙げ、決定や証拠を会話間で保ち、ソース履歴が不完全な場合の境界を明示する仕組みとして紹介している。

## 依存関係

- READMEはMarkdownとPythonを示し、継続性ランタイムの条件をPython 3.7以降としている。任意ツールは別プロジェクトで、MUSEに同梱されず、通常のResumeとSaveには不要と記載されている。

## 実行条件

- README記載のPythonランタイム条件はPython 3.7以降。対応クライアント向けのインストール形式はツールごとに異なる。READMEはシステムプロンプトを扱えるAIツールでも利用可能と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、リポジトリをcloneし、対話セットアップなら `cd muse && ./setup.sh` を実行する。対象ツール向けに導入する場合は `./scripts/install.sh --tool cursor --target /path/to/your-project` の例がある。READMEにはCodex向けの指定や他ツール向けの形式も掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
