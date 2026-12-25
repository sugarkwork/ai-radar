---
name: "teach-me-everything"
genre: "coding-agent"
url: "https://github.com/atharva557/teach-me-everything"
flags: ["unverified"]
risk_notes: "READMEではClaudeで作成・テストしたとされる一方、Codex、Antigravityなど他ツール向けの手順は未テストと明記されています。"
repo: "atharva557/teach-me-everything"
stars: 215
forks: 30
open_issues: 0
size_kb: 4504
language: "HTML"
created: "2026-12-15"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Ryrenz/status/2136372884654215214"]
fetched_at: "2026-12-25T17:20:16.060458+00:00"
---

# teach-me-everything

## 出来ること

- 任意のトピックや学習資料から、説明レベル切替、解答付き例題、インタラクティブ要素、小テスト、フラッシュカード、要約などを含むHTML形式の学習用書籍を作るスキル。READMEによると、完成した書籍は単一ファイルで、オフライン利用にも対応する設計です。

## 目的・背景

- 試験、授業、興味、仕事など学習目的に応じて内容を調整する。READMEでは、読者はインストールやアカウントなしで書籍を読める一方、書籍の生成にはClaudeまたはスキルを読める別のAIツールが必要と説明されています。

## 依存関係

- Claude Codeなどのコマンドラインツールで利用する場合、書籍の生成・確認にPython 3が必要とREADMEに記載されています。Claudeアプリでの生成はアプリ内サンドボックスで行うと説明されています。

## 実行条件

- ClaudeアプリではCode execution and file creationを有効にし、リリースのZIPをプラグインまたはスキルとして導入します。Claude Codeでは有料ClaudeプランまたはAPIアカウントが必要とREADMEに記載されています。Codexではスキルを所定のフォルダーへ展開して再起動する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのlatest releaseから対象ツール用のZIPまたはスキルファイルを取得し、READMEのツール別手順で導入します。起動後、作りたい書籍の題材と目的を依頼します。Node.js利用者向けには、`npx skills add atharva557/teach-me-everything -g -a codex -a antigravity -a claude-code`による導入例も記載されています。

## 変更履歴

- 2026-12-25: 初回登録
