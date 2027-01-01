---
name: "Claw Code"
genre: "coding-agent"
url: "https://github.com/ultraworkers/claw-code"
repo: "ultraworkers/claw-code"
license: "MIT"
stars: 194015
language: "Rust"
created: "2026-03-31"
updated: "2027-01-01"
forks: 106232
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 30898
archived: false
flags: ["unverified"]
risk_notes: "公式READMEはClaw Codeを「not the serious production project」と位置づけ、通常の製品として手操作する想定ではないと説明している。また、READMEは現行Rust実装について述べる一方、measured値は2027-01-01時点のリポジトリ統計であり、README内の個別手順や機能の現行性を独立検証していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Karloeb0/status/2138278936903823609"]
fetched_at: "2027-01-01T22:08:35.776808+00:00"
---

# Claw Code

## 出来ること

- 公式READMEはClaw CodeをRust製の`claw` CLI agent harnessの公開実装と説明している。READMEに掲載された手順では、プロンプトの実行と対話セッションの開始ができる。READMEは、ACP/Zed daemonやJSON-RPC entrypointはまだ提供されていないとも明記している。

## 目的・背景

- READMEは本リポジトリを、agent harnessによって管理・維持される展示物に近いものと位置づけている。実際の作業にはLazyCodexまたはGajae-Codeを使うよう案内している。

## 依存関係

- READMEのQuick startはRust toolchain、Git、Anthropic API keyを使う。READMEはこのAPIキーがClaudeのサブスクリプションではなくAnthropic API keyであると明記している。

## 実行条件

- READMEはWindowsのPowerShellをサポート対象として説明し、Windowsでは実行ファイル名が`claw.exe`と案内している。Quick startはリポジトリをcloneしてRust workspaceをビルドする方法を示す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順: `git clone https://github.com/ultraworkers/claw-code`、`cd claw-code/rust`、`cargo build --workspace`。続いて`ANTHROPIC_API_KEY`を設定し、`./target/debug/claw doctor`で確認、`./target/debug/claw prompt "say hello"`でプロンプトを実行する。対話セッションは`./target/debug/claw`で開始する。PowerShellでは`.targetdebugclaw.exe`相当のパスを使うか、README記載の`cargo run -- prompt "say hello"`を利用する。

## 変更履歴

- 2027-01-01: 初回登録
