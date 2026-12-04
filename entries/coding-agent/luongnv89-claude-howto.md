---
name: "Claude How To"
genre: "coding-agent"
url: "https://github.com/luongnv89/claude-howto"
repo: "luongnv89/claude-howto"
license: "MIT"
stars: 47763
language: "Python"
created: "2025-11-07"
updated: "2026-11-21"
forks: 5781
open_issues: 59
commits_30d: 30
commit_cadence: "daily"
commits_90d: 47
size_kb: 19132
archived: false
flags: ["unverified"]
risk_notes: "「production-ready templates」「11-13 hours」などの効果・所要時間はREADMEの作者による説明で、独立検証はしていない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120369425602031922"]
fetched_at: "2026-12-01T12:25:26.668838+00:00"
---

# Claude How To

## 出来ること

- READMEによると、Claude Codeのslash commands、memory、checkpoints、skills、hooks、MCP、subagents、advanced features、pluginsを10モジュールで学べる。コピー用の設定例やテンプレート、Mermaid図、自己評価クイズを提供すると説明されている。

## 目的・背景

- READMEは、公式ドキュメントが個々の機能を説明していても機能を組み合わせたワークフローや段階的な学習経路が分かりにくい、という課題を挙げている。これに対し、初級から上級へ進む例中心の学習ガイドとして構成されている。

## 依存関係

- 学習対象の実行環境としてClaude Codeを前提にした手順がREADMEに記載されている。ガイドのテンプレートや全モジュールが必要とする依存関係は、添付READMEだけでは確認できない。

## 実行条件

- READMEの最短手順はGitでリポジトリを取得し、選んだslash commandやskillのファイルをプロジェクトまたはユーザーのClaude設定ディレクトリへコピーして、Claude Codeから使う流れ。詳しいインストール案内としてネイティブインストーラー、Homebrew、WinGetなども挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/luongnv89/claude-howto.git` を実行する。2. `01-slash-commands/optimize.md` を対象プロジェクトの `.claude/commands/` にコピーする。3. Claude Codeで `/optimize` を入力する。READMEには続けてmemory設定やskillのコピー例もある。

## 変更履歴

- 2026-12-04: 初回登録
