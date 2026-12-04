---
name: "Dodaios"
genre: "agent-framework"
url: "https://github.com/Dodaios/Dodaios"
repo: "Dodaios/Dodaios"
license: "Apache-2.0"
stars: 462
language: "Python"
created: "2026-05-31"
updated: "2026-11-27"
forks: 168
open_issues: 43
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 858150
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "README内のライセンス表示（MIT）と提供されたGitHub API測定値（Apache-2.0）が一致しません。 READMEはMITライセンスと記載していますが、提供された測定値はApache-2.0です。ライセンスの不一致は未解決です。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120064608111050991"]
fetched_at: "2026-11-27T23:11:26.004915+00:00"
---

# Dodaios

## 出来ること

- READMEでは、モデルを接続し、音声で操作するデスクトップAIエージェントとして紹介されています。コーディング用途ではClaude CodeまたはCodexなどのコーディングエージェントを別途インストールしてサインインするよう案内しています。

## 目的・背景

- READMEは「One self-improving AI agent that manages them all.」を掲げ、複数の作業を管理する単一のAIエージェントを目指すと説明しています。これはREADME上のプロジェクト説明です。

## 依存関係

- 初回起動時にモデルを1つ接続します。コーディング作業ではClaude CodeやCodexなどのコーディングエージェントのインストールとサインインが必要とREADMEにあります。その他の依存関係は提示されたREADME抜粋から確認できません。

## 実行条件

- README記載のインストール対象はmacOS、Linux、Windowsです。インストーラーは独自のPython環境をセットアップすると説明されています。必要なモデルやコーディングエージェントの利用条件、料金は提示範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL https://raw.githubusercontent.com/Dodaios/Dodaios/main/install/install.sh | bash`、WindowsのPowerShellでは `irm https://raw.githubusercontent.com/Dodaios/Dodaios/main/install/install.ps1 | iex` でインストールするとREADMEにあります。初回起動でエージェント名、モデル接続、対話方法を設定し、起動は `dodaios`、更新は `dodaios update` です。

## 変更履歴

- 2026-12-04: 初回登録
