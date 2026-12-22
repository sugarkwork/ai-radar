---
name: "Emdash Classic"
genre: "coding-agent"
url: "https://github.com/generalaction/emdash"
repo: "generalaction/emdash"
license: "Apache-2.0"
stars: 6389
language: "TypeScript"
created: "2025-08-28"
updated: "2026-12-22"
forks: 715
open_issues: 92
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 184346
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135150572516888958"]
fetched_at: "2026-12-22T06:32:37.590432+00:00"
---

# Emdash Classic

## 出来ること

- Claude Code、Codex、OpenCodeなどのコーディングエージェントを並行実行し、それぞれを独立したGit worktreeとブランチで管理できます。差分の確認、Pull Requestの作成、CIチェックの確認、マージをアプリ内で行えるとREADMEに記載されています。Linear、GitHub、Jiraなどのチケットをエージェントに送る機能や、SSH/SFTP経由のリモート作業にも対応すると説明されています。

## 目的・背景

- 複数のコーディングエージェントをターミナル間で切り替えずに並行して扱うためのデスクトップアプリです。これらの機能説明は公式READMEに基づきます。

## 依存関係

- READMEは、インストール済みのエージェント提供元CLIを自動検出すると説明しています。各CLIや提供元の要件はREADMEの記載範囲では不明です。

## 実行条件

- README記載の配布対象はmacOS（Apple Silicon・Intel）、Windows、Linux x64・ARM64です。リモートプロジェクトではSSH/SFTPを使用し、SSH agent、鍵、パスワードによる認証が可能とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのInstallation表に従い、macOSでは `brew install --cask emdash` または掲載されたDMG、Windowsでは掲載されたEXEインストーラー、Linuxではアーキテクチャに合うAppImage・DEB・RPMを選びます。各配布リンクはREADMEのInstallation表にあります。

## 変更履歴

- 2026-12-22: 初回登録
