---
name: "Cua"
genre: "agent-framework"
url: "https://github.com/trycua/cua"
repo: "trycua/cua"
license: "MIT"
stars: 36758
language: "Rust"
created: "2025-01-31"
updated: "2026-12-22"
forks: 2793
open_issues: 1705
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 854825
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/stretchcloud/status/2134965855398281385"]
fetched_at: "2026-12-22T09:29:25.677644+00:00"
---

# Cua

## 出来ること

- 公式READMEによると、Cua Driverはエージェント向けのネイティブGUI・ブラウザー自動化を提供し、CLI、MCP、型付きSDKから利用できます。READMEはmacOS・Windows・Linuxを対象に挙げています。作者の説明する用途・対応範囲であり、ここでは独立した実機検証をしていません。

## 目的・背景

- READMEは、エージェントがデスクトップアプリやブラウザーを操作するためのツールとしてCua Driverを説明しています。Cua Cloudでは同じMCPツールスキーマを使う専用macOS環境を提供するとしています。

## 依存関係

- READMEには別途必要な依存関係の一覧はありません。

## 実行条件

- READMEはCua Driverのローカル実行先としてmacOS・Windows・Linuxを挙げ、Cua CloudについてはCua管理の専用Apple silicon上のmacOS環境と説明しています。プラットフォームごとの制約はREADMEが案内するplatform support資料を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のインストールコマンドは、macOS/Linuxでは `/bin/bash -c "$(curl -fsSL https://cua.ai/driver/install.sh)"`、Windows PowerShellでは `irm https://cua.ai/driver/install.ps1 | iex` です。READMEは導入後の例として、エージェントにCalculatorで6×7を計算させ、画面に42と表示されたことを確認させる手順を案内しています。

## 変更履歴

- 2026-12-22: 初回登録
