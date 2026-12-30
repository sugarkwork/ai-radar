---
name: "XPower Banq CLI"
genre: "mcp-server"
url: "https://github.com/blackhan-software/xpower-banq-cli"
repo: "blackhan-software/xpower-banq-cli"
license: "GPL-3.0"
stars: 1
language: "TypeScript"
created: "2024-08-17"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 67
commit_cadence: "daily"
commits_90d: 87
size_kb: 1387
archived: false
flags: ["unverified"]
risk_notes: "README本文は提示分で末尾が途中までのため、banq-mcp の接続設定や利用可能なツール詳細は確認できない。投稿者が述べる xpowerbanq との連携動作は独立確認していない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/notexeditor/status/2138266470509420990"]
fetched_at: "2026-12-30T14:37:01.991623+00:00"
---

# XPower Banq CLI

## 出来ること

- READMEは `banq` CLIをXPOW・APOWの供給、借入、返済、償還、ポジション管理、金利照会などに使うと説明する。`banq-mcp` は読み取り専用MCPサーバーとしてビルドできる。投稿者はローカルの `banq-mcp` を使い `xpowerbanq` と連携すると述べているが、具体的な接続設定とツール一覧は提示されたREADME範囲で確認できない。

## 目的・背景

- XPOW・APOWの貸借と関連操作をCLIで行い、読み取り専用MCPサーバーも構築できるリポジトリ。

## 依存関係

- READMEはビルドにDeno v2.0.0以上と依存関係のインストールを記載する。

## 実行条件

- README記載のビルド対象はLinux、macOS、Windowsの64-bit。ネットワークはAvalanche C-Chain mainnet（43114）が既定で、Fuji testnet（43113）も指定可能。RPC接続先を設定でき、操作に応じて秘密鍵またはLedgerハードウェアウォレットが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Deno v2.0.0以上を用意し、リポジトリで `deno install` を実行する。読み取り専用MCPサーバーは `deno task build-banq-mcp` でビルドする。README範囲にはクライアント側の接続設定例はない。

## 変更履歴

- 2026-12-30: 初回登録
