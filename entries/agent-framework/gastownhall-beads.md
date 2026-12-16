---
name: "Beads (bd)"
genre: "agent-framework"
url: "https://github.com/gastownhall/beads"
repo: "gastownhall/beads"
license: "MIT"
stars: 29673
language: "Go"
created: "2025-10-12"
updated: "2026-12-16"
forks: 2001
open_issues: 1871
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 232203
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「Fable 5.2」との互換性や、紹介された一連の効果はREADMEでは確認できません。実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/eng_khairallah1/status/2121703811492491709"]
fetched_at: "2026-12-16T07:47:15.920006+00:00"
---

# Beads (bd)

## 出来ること

- AIエージェント向けの永続的で構造化された記憶として、依存関係を持つタスクグラフを管理します。READMEには、ブロッカーのない作業の一覧表示、タスクの作成・取得・担当設定・完了、タスク間の依存関係設定、複数マシンやエージェント間の同期が記載されています。

## 目的・背景

- READMEでは、散在するMarkdownの計画を依存関係付きのグラフに置き換え、長期にわたる作業でエージェントが文脈を失わないようにするツールと説明されています。これはREADMEによる機能説明で、独立した効果検証ではありません。

## 依存関係

- READMEはDoltを基盤として挙げ、macOS、Linux、Windows、FreeBSDを対応プラットフォームとして記載しています。インストール方法としてHomebrew、npm、インストールスクリプトなどを案内しています。

## 実行条件

- READMEのQuick StartではCLIをインストールし、利用するプロジェクトで `bd init` を実行します。Codex向け設定は `bd setup codex` と案内されています。詳細なインストール要件はREADMEが案内するインストールガイドを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：1) `curl -fsSL https://raw.githubusercontent.com/gastownhall/beads/main/scripts/install.sh | bash` でCLIをインストール。2) `cd your-project`。3) `bd init`。任意で `bd setup codex` を実行します。基本操作には `bd ready`、`bd update <id> --claim`、`bd close <id>` などが示されています。

## 変更履歴

- 2026-12-16: 初回登録
