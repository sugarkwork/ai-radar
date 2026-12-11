---
name: "BrowserSkill"
genre: "coding-agent"
url: "https://github.com/Tencent/BrowserSkill"
repo: "Tencent/BrowserSkill"
license: "MIT"
stars: 11052
language: "TypeScript"
created: "2026-06-22"
updated: "2026-12-11"
forks: 824
open_issues: 140
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25277
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/awe0_io/status/2121270910925844911"]
fetched_at: "2026-12-11T20:26:12.671267+00:00"
---

# BrowserSkill

## 出来ること

- 公式READMEによると、BrowserSkillはAIエージェントを既存のChromeまたはMicrosoft Edgeに接続し、ブラウザーのログイン状態を使ってページの閲覧、クリック、入力、フォーム操作、タブ管理などを行う。作業は専用のAgent Windowに表示され、利用者が操作を引き継げる。既存タブは明示的に借用して返却できる。これらはREADMEの機能説明であり、ここでは独立した実機確認をしていない。

## 目的・背景

- 利用中のブラウザーをエージェントの作業場所として接続し、既存のログイン状態を使ったウェブ作業を可能にすることを目的としている。

## 依存関係

- ローカル自動化ではAIエージェント、`bsk` CLI（バックグラウンドdaemonを含む）、ブラウザー拡張機能が必要。エージェントはshellまたはMCPに対応し、BrowserSkill skillを利用できる必要がある。

## 実行条件

- README記載の対応環境はCLI/daemonがmacOS（Apple Silicon、Intel）、Linux（x64、ARM64）、Windows（x64）。拡張機能はChromium 125以降のChromeおよびMicrosoft Edge。その他のChromiumブラウザーは互換性が保証されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動セットアップ手順：1) macOS/Linuxでは `curl -fsSL https://raw.githubusercontent.com/Tencent/BrowserSkill/main/install.sh | sh`、Windows PowerShellでは `irm https://raw.githubusercontent.com/Tencent/BrowserSkill/main/install.ps1 | iex` でCLIをインストールし、`bsk --version` で確認する。2) Chrome Web StoreまたはEdge Add-onsから拡張機能を入れ、接続を有効にする。3) `bsk install-skill` を実行し、利用するエージェント環境を選ぶ。READMEはローカルpairingを任意としている。

## 変更履歴

- 2026-12-11: 初回登録
