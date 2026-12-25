---
name: "Rustyard"
genre: "mcp-server"
url: "https://github.com/rustyardorg/rustyard"
repo: "rustyardorg/rustyard"
license: "MIT"
stars: 1648
language: "Rust"
created: "2026-12-14"
updated: "2026-12-25"
forks: 151
open_issues: 49
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15146
archived: false
flags: ["unverified"]
risk_notes: "投稿はMCPサーバーでエージェントがツールを検索・インストールできると述べていますが、提供されたREADME本文ではMCPの具体的な操作範囲を確認できません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TheArthiAI/status/2136473146920489329"]
fetched_at: "2026-12-25T20:32:49.781024+00:00"
---

# Rustyard

## 出来ること

- Rust製アプリを検索し、インストール・更新するアプリストア兼パッケージマネージャー。READMEによると、Windows・macOS・Linuxに対応し、ダウンロード時に公開チェックサムを照合する。ローカル・リモートのMCPサーバー、REST API、JSON形式のレジストリも案内されている。

## 目的・背景

- READMEは、普段使っているソフトウェアに代わるRust製アプリを見つけて導入するためのアプリストアとして説明している。代替アプリが元のソフトをどの程度置き換えられるか、未対応の機能は何かも示すとしている。

## 依存関係

- 提供されたREADME本文では、アプリ利用時の依存関係は確認できない。ソースからインストールする場合はRust 1.89以降が必要と記載されている。

## 実行条件

- README記載の配布条件は、Windows 10/11（x64・Arm64）、macOS 11以降（Apple silicon・Intel）、LinuxのCLI（x86-64・ARM64）など。パッケージ形式ごとの対応条件はREADMEのInstall表を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のmacOS手順は `brew install --cask rustyardorg/tap/rustyard`。WindowsはPowerShellで `irm https://rustyard.store/install.ps1 | iex`。ソースからはRust 1.89以降で `cargo install --git https://github.com/rustyardorg/rustyard --locked rustyard`。

## 変更履歴

- 2026-12-25: 初回登録
