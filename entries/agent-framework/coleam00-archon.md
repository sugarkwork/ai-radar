---
name: "Archon"
genre: "agent-framework"
url: "https://github.com/coleam00/Archon"
repo: "coleam00/Archon"
license: "MIT"
stars: 24126
language: "TypeScript"
created: "2025-02-07"
updated: "2026-12-15"
forks: 3543
open_issues: 313
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 127751
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/eng_khairallah1/status/2121703811492491709"]
fetched_at: "2026-12-16T07:51:00.127218+00:00"
---

# Archon

## 出来ること

- READMEでは、YAMLワークフローにAIエージェント、スクリプト、bashコマンド、人の判断待ちを組み合わせ、ソフトウェア開発などの工程を実行するツールとして説明されている。バンドルされたSDLC packは、issueからpull requestまでの工程を扱う例として紹介されている。

## 目的・背景

- READMEでは、作業手順・チェック・承認ゲートをワークフローとして定義し、実行ごとのばらつきを抑えながら、人の判断が必要な段階で処理を止めて確認できるようにすることを目的として説明している。

## 依存関係

- READMEのQuickstartではClaude Codeをインストールしてサインインするか、Codexをインストールする手順が示されている。ArchonはClaude Code、Codex、Piの各CLIまたはSDKを通じてエージェントを実行すると説明されている。

## 実行条件

- READMEにはmacOS/Linux向けインストーラー、Windows PowerShell向けインストーラー、Homebrew経由の導入手順が記載されている。SQLiteが既定で、PostgreSQLも利用可能と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、Claude CodeとサインインまたはCodexを用意し、OSに合ったインストール手順を実行する。続いてgitリポジトリで `archon workflow list` を実行し、例として `archon workflow run archon-investigate "Why does the login test fail?"` を実行する。コンソールで確認する場合は `archon serve`、端末で確認する場合は `archon workflow attention` を使う。

## 変更履歴

- 2026-12-16: 初回登録
