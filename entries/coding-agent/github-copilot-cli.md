---
name: "GitHub Copilot CLI"
genre: "coding-agent"
url: "https://github.com/github/copilot-cli"
repo: "github/copilot-cli"
license: "unknown"
stars: 11626
language: "Python"
created: "2023-01-06"
updated: "2027-01-02"
forks: 1985
open_issues: 2288
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 51
size_kb: 919
archived: false
flags: ["unverified"]
risk_notes: "READMEでは有効なCopilotサブスクリプションが前提とされている。ライセンスは確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GHCopilotLog/status/2129954148476985641"]
fetched_at: "2027-01-02T09:42:45.717630+00:00"
---

# GitHub Copilot CLI

## 出来ること

- 端末から自然言語でコードの作成、デバッグ、理解、リファクタリングを支援する。READMEはGitHubのリポジトリ、issue、pull requestとの連携や、カスタムMCPサーバーによる拡張にも触れている。利用可能なモデルはREADME記載時点でClaude Sonnet 4.5が既定で、/modelからClaude Sonnet 4やGPT-5などを選択できると説明されている。

## 目的・背景

- GitHub Copilotのコーディング支援を端末に提供し、コードやGitHubのコンテキストを使った対話型の作業を可能にする。

## 依存関係

- READMEでは有効なCopilotサブスクリプションを前提条件としている。WindowsではPowerShell v6以上が必要。LSP機能を使う場合、LSPサーバーは同梱されず、利用者が別途インストールする。

## 実行条件

- 対応OSはLinux、macOS、Windows。インストール方法としてmacOS/Linux向けスクリプトとHomebrew、Windows向けWinGet、全対応OS向けnpmを記載。初回利用時はGitHub認証が必要で、組織またはEnterpriseの管理者がCLIを無効化している場合は利用できないことがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmの場合は `npm install -g @github/copilot` でインストールし、コードのあるフォルダーで `copilot` を起動する。未ログインなら `/login` の案内に従う。LSPを設定する場合はユーザー設定 `~/.copilot/lsp-config.json` またはリポジトリ設定 `.github/lsp.json` にサーバー情報を記載し、対話セッションで `/lsp` を実行して状態を確認する。

## 変更履歴

- 2027-01-02: 初回登録
