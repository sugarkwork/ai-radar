---
name: "Coordinator"
genre: "coding-agent"
url: "https://github.com/petekp/coordinator"
repo: "petekp/coordinator"
license: "MIT"
stars: 62
language: "Python"
created: "2026-11-15"
updated: "2026-12-27"
forks: 9
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2439
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の「两个 Claude Code 技能」（Claude Codeの2つのスキル）という説明と、対象リポジトリREADMEが4つのスキルと説明している内容が食い違う。READMEの4スキルの説明を採用。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124827890927734997"]
fetched_at: "2026-12-27T12:17:25.452831+00:00"
---

# Coordinator

## 出来ること

- Claude Codeの1セッションを作業管理役にし、タスクごとにブリーフを作成して別のエージェントセッションへ委任する。各委任先には独立したGit worktree、ブリーフ、Herdrアプリ内のタブが用意される。管理役は質問や完了を受け取り、成果を確認し、終了後の整理を行う。最大3つの委任先を同時に動かす。READMEでは、Coordinator、fleet-sweep、coordinator-setup、meta-coordinatorの4つのClaude Codeスキルを説明している。

## 目的・背景

- ドメインやプロジェクト単位で作業をまとめ、利用者は管理役の1セッションとやりとりしながら、複数タスクを並行して進める構成。状態は管理役のnotesに保持し、プロジェクトの判断・計画・報告はプロジェクト側の文書に置くとREADMEに説明されている。

## 依存関係

- README記載の必須ツールはherdr-core（hc）、Herdrアプリ、Claude Code、Python 3.9以降、git。GitHubリポジトリを扱うドメインでは、サインイン済みのghも必要。Codexは委任先に選ぶ場合の任意要件。Pythonスクリプトは標準ライブラリのみを使うとREADMEに記載。

## 実行条件

- READMEではmacOS上でherdr-core 0.1.21、Herdrアプリ0.1.15、Claude Code 2.1.325を使ってテストしたと記載。Python 3.9以降が必要。これらはREADME上の説明であり、独立した実機検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入手順は、`git clone https://github.com/petekp/coordinator.git ~/src/coordinator` の後に `~/src/coordinator/install.sh` を実行すること。スクリプトはスキルを`~/.claude/skills`と`~/.agents/skills`へリンクし、必要ツールを確認する。導入後はClaude Codeで `/coordinator <domain or project>` を実行して開始する。更新はclone先で `git pull`。

## 変更履歴

- 2026-12-27: 初回登録
