---
name: "LeanCTX"
genre: "coding-agent"
url: "https://github.com/yvgude/lean-ctx"
repo: "yvgude/lean-ctx"
license: "Apache-2.0"
stars: 4112
language: "Rust"
created: "2026-03-23"
updated: "2027-01-02"
forks: 386
open_issues: 12
commits_30d: 76
commit_cadence: "daily"
commits_90d: 100
size_kb: 233804
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、記載された機能・効果の独立検証は未実施。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2129952691615125548"]
fetched_at: "2027-01-02T09:59:29.704899+00:00"
---

# LeanCTX

## 出来ること

- READMEによると、LeanCTXはAIツールがファイルを開く、コマンドを実行する、コードを検索する際に、タスクに必要なコンテキストを渡し、アクセス規則を適用して配信内容を記録する。ファイルのシグネチャや指定行範囲の読み取り、検索、シェル出力の整理、セッションをまたぐ知識の保持、配信内容の確認機能を説明している。MCPサーバー、シェルフック、ローカルリクエストプロキシを提供。READMEは、これらの制御はLeanCTXを通る呼び出しに限られ、OSサンドボックスではないと明記している。

## 目的・背景

- READMEは、AIエージェントへファイル全体や冗長なコマンド出力を渡す代わりに、タスクに必要な部分を選択し、アクセスルールと配信記録を設ける用途を掲げている。トークン削減や費用への影響はセッション長、プロバイダー価格、LeanCTXを通るコンテキスト量に依存すると説明しており、一定の節約効果は保証していない。

## 依存関係

- READMEではRust製のオープンソースエンジンで、アカウント不要と説明。配布・導入方法としてインストールスクリプト、Homebrew、npm、Cargo、AURを掲載している。個別の依存パッケージ一覧は提示されたREADME本文では確認できない。

## 実行条件

- README記載のインストールスクリプトはmacOSとLinux向け。npmのグローバルパッケージはWindowsでも利用可能とされ、Windowsでソースからビルドする場合はPowerShellでリポジトリを取得して`./install.ps1`を実行する手順がある。Claude Code、Cursor、Codexを第一級のセットアップ対象とし、ほかのツール用セットアップやMCP接続も記載。利用可能な接続方式や制約はホストごとに異なるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) macOS/Linuxでは`curl -fsSL https://leanctx.com/install.sh | sh`、または対応するパッケージ手段でインストール。2) `lean-ctx wrap claude`（例。`cursor`、`codex`なども指定可能）で接続し、`lean-ctx doctor`で設定を確認。3) AIツールを再起動して利用し、`lean-ctx cockpit`で動作状況を確認する。複数ツールをまとめて接続する場合は`lean-ctx onboard`。

## 変更履歴

- 2027-01-02: 初回登録
