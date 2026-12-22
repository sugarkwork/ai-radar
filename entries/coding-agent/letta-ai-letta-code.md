---
name: "Letta Code"
genre: "coding-agent"
url: "https://github.com/letta-ai/letta-code"
repo: "letta-ai/letta-code"
stars: 4048
forks: 503
open_issues: 50
size_kb: 147103
language: "TypeScript"
created: "2025-10-25"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:28:08.785820+00:00"
---

# Letta Code

## 出来ること

- エージェントの記憶とコンテキストをGitで管理し、メッセージ検索、スキル、サブエージェント、フック、定期実行を設定できる。CLIやブラウザ、Slack、Telegramなどから利用できる。

## 目的・背景

- 継続的な記憶を持つエージェントを開発作業や常時稼働のタスクに利用するための基盤。READMEではエージェントが記憶やスキルを書き換えて適応すると説明している。実用上の改善幅は未確認。

## 依存関係

- npm、uv、pipxでインストールできる。uv/pipx版はNode.jsを同梱し、Python 3.9以上を要する。

## 実行条件

- READMEによるとuv/pipx版の対応環境はglibc Linux 2.28以上のx86-64/ARM64、macOS 14以上、Windows x64。Alpine/musl、32ビット、Windows ARM64は非対応。Letta Cloudを既定で使用し、ローカル実行も選択できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g @letta-ai/letta-code` を実行する。代替は `uv tool install letta` または `pipx install letta`。
2. プロジェクトディレクトリで `letta` を起動し、初回にCloudまたはローカルを選ぶ。
3. 必要に応じて `/connect` でLLM APIキーを設定し、`/model` でモデルを選ぶ。
4. チュートリアルは `letta --new-agent --personality tutorial`。

## 変更履歴

- 2026-12-22: 初回登録
