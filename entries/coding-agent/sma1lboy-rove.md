---
name: "Rove"
genre: "coding-agent"
url: "https://github.com/Sma1lboy/rove"
repo: "Sma1lboy/rove"
license: "MIT"
stars: 206
language: "TypeScript"
created: "2026-05-09"
updated: "2027-01-01"
forks: 15
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 836735
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138783276601094191"]
fetched_at: "2027-01-01T12:30:14.329372+00:00"
---

# Rove

## 出来ること

- ターミナル向けのエージェント開発環境。複数のコーディングエージェントを同じ画面で扱い、セッションごとにGit worktreeとブランチを作成する。セッションの継続、レビュー、ブラウザーやデスクトップからのアクセス、スケジュール実行、Agent APIもREADMEに記載されている。

## 目的・背景

- READMEでは、複数エージェントを併用し、利用枠に達した際に別エージェントへ切り替えることや、作業を並行して進める用途を説明している。

## 依存関係

- Gitと、PATH上で利用できるコーディングエージェントCLIが少なくとも1つ必要。Bun 1.3.11以上で動作する。ネイティブWindowsではNode.jsとGit for WindowsのGit Bashが必要で、npm経由でインストールする。

## 実行条件

- macOS、Linux、Windowsに対応。インストールスクリプトはmacOS、Linux、WSL向け。READMEにはnpm、Bun、npxでの導入方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のシェル手順: `curl -fsSL https://rove.run/install.sh | sh`、`export PATH="$HOME/.bun/bin:$PATH"`、作業リポジトリへ移動して `rove` を実行し、`n` で最初のセッションを開始する。GitとエージェントCLIが必要。

## 変更履歴

- 2027-01-01: 初回登録
