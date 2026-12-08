---
name: "Free Claude Code"
genre: "coding-agent"
url: "https://github.com/Alishahryar1/free-claude-code"
repo: "Alishahryar1/free-claude-code"
license: "unknown"
stars: 78180
language: "Python"
created: "2026-01-28"
updated: "2026-12-07"
forks: 12189
open_issues: 476
commits_30d: 74
commit_cadence: "daily"
commits_90d: 100
size_kb: 19919
archived: false
flags: ["unverified"]
risk_notes: "無料枠の提供状況と利用上限はプロバイダーが管理し、変更される。特定のモデルの恒常的な無料利用や、無料利用の条件はREADMEからは確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/RoundtableSpace/status/2121003856280657921"]
fetched_at: "2026-12-08T17:42:58.527580+00:00"
---

# Free Claude Code

## 出来ること

- READMEによると、複数のコーディングエージェントを複数のモデルプロバイダーへ接続し、Claude Code、Codexなどから利用できる。対応ハーネスは12種類、プロバイダーは61種類と記載されている。

## 目的・背景

- READMEでは、無料・有料・サブスクリプション・ローカルのプロバイダーを使い、コーディングエージェントを利用するための独立したオープンソースプロジェクトと説明している。Anthropicとは提携・承認関係にない旨も明記されている。

## 依存関係

- READMEはPython 3.14とパッケージマネージャーuvを掲示している。インストール手順はmacOS/Linux向けシェルコマンドとWindows PowerShellコマンドを示す。

## 実行条件

- README記載の手順では、インストール時にコーディングエージェントを少なくとも1つ選ぶ。Linuxではfcc-serverを起動し、サーバーのターミナルを開いたままにする。Windows/macOSではデスクトップまたはスタートメニューから起動できる。プロバイダー利用には、そのプロバイダーのAPIキーなど設定が必要となる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、macOS/Linuxでは `curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.sh" | sh`、Windows PowerShellでは `& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.ps1")))` でインストールする。起動後、Admin UIのProvidersでプロバイダーを設定し、モデルを選択してApplyする。Claude Codeは `fcc-claude`、Codexは `fcc-codex` で起動する。

## 変更履歴

- 2026-12-08: 初回登録
