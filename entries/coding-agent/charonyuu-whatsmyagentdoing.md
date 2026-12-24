---
name: "whatsmyagentdoing"
genre: "coding-agent"
url: "https://github.com/Charonyuu/whatsmyagentdoing"
repo: "Charonyuu/whatsmyagentdoing"
license: "MIT"
stars: 415
language: "JavaScript"
created: "2026-10-23"
updated: "2026-12-23"
forks: 77
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 100
size_kb: 15324
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/dextune/status/2123302754978537686"]
fetched_at: "2026-12-24T19:47:19.295514+00:00"
---

# whatsmyagentdoing

## 出来ること

- Claude Code、Codex、Gemini CLIなどのローカルセッションを読み取り、状態、実行中のツール、最近の会話、利用状況をブラウザー上のオフィス画面に表示する。通知、停滞表示、セッション再開コマンドのコピー、日次レポートにも対応するとREADMEに記載。

## 目的・背景

- 複数のコーディングエージェントが作業中か、入力待ちか、完了したかを一画面で把握するためのダッシュボード。READMEはローカルで動作し、データはマシン外へ送信されないと説明している。

## 依存関係

- READMEによると実行時依存パッケージのインストールは不要。Node.js 18以上が必要で、OpenCode、Hermes、OpenClawを含める場合は22.13以上。3D表示にはKenneyのCC0モデルを使用し、3Dバンドルは選択時に読み込まれる。

## 実行条件

- リポジトリをClaude Code用またはCodex用のスキルディレクトリへcloneしてNode.jsのバージョンを確認し、新しいセッションで `/myoffice` を実行する方法がREADMEにある。clone先から `node bin/cli.js` を直接実行する方法も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexの場合は `git clone --depth 1 https://github.com/Charonyuu/whatsmyagentdoing ~/.codex/skills/myoffice` を実行し、Node.js 18以上を確認。新しいセッションで `/myoffice` を入力する。

## 変更履歴

- 2026-12-24: 初回登録
