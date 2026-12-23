---
name: "möbius"
genre: "agent-framework"
url: "https://github.com/citizenhicks/mobius"
repo: "citizenhicks/mobius"
stars: 701
forks: 11
open_issues: 1
size_kb: 50881
language: "Rust"
created: "2026-07-24"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135476077703422108"]
fetched_at: "2026-12-23T03:12:00.015781+00:00"
---

# möbius

## 出来ること

- Rust製のエージェント実行環境。コアフレームワーク、セルフホスト型ゲートウェイ、ターミナルクライアント、ネイティブmacOSアプリで構成される。READMEによると、Botのモデル・指示・機能・承認方針、ワークスペースごとのチャットや定期実行を扱える。シェルコマンドはmacOSではSeatbelt、LinuxではBubblewrapでサンドボックス実行され、利用できない場合は失敗する設計と記載されている。

## 目的・背景

- READMEは、エージェントをアプリやフロントエンドに組み込むためのRustフレームワークと、複数クライアントから利用できるゲートウェイを提供すると説明している。README記載のベンチマークでは、Terminal-Bench 4.0の20タスクをGPT-6 Lunaで比較し、両CLIが各3件合格、möbiusのトークン使用量が48.9%少なく、ピークRAM中央値が0.26 GiB対1.95 GiB、合計エージェント時間は17.9%長かったと報告している。これはREADMEに掲載された比較結果であり、ここでは独立に再測定していない。

## 依存関係

- Cargoから導入する場合はRust 1.100.0以降が必要。Linuxでサンドボックス実行するにはBubblewrapが必要。READMEではQuick Connect用のcloudflaredを別途インストールするよう案内している。

## 実行条件

- README記載の配布アーカイブ対象はApple Silicon搭載macOS（aarch64-apple-darwin）とx86_64 Linux（x86_64-unknown-linux-gnu）。macOSまたはLinuxでHomebrew導入手順が案内されている。macOSアプリはネイティブアプリとして案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewの場合、`brew tap citizenhicks/mobius`、`brew trust citizenhicks/mobius`、`brew install mobius-cli` を実行する。任意でmacOSアプリは `brew install --cask mobius-app`。利用するプロジェクトへ移動して `mobius` を起動する。初回起動時にローカルゲートウェイを開始し、プロバイダー接続を案内するとREADMEに記載されている。

## 変更履歴

- 2026-12-23: 初回登録
