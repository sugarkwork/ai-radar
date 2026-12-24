---
name: "Rustify"
genre: "coding-agent"
url: "https://github.com/erkamyaman/rustify"
repo: "erkamyaman/rustify"
license: "MIT"
language: "Rust"
created: "2026-12-17"
updated: "2026-12-23"
open_issues: 5
commit_cadence: "daily"
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、現行版はApple Silicon Mac向けで、Windows/Linux版は予定です。0.4.1はad hoc署名で公証されておらず、macOSにブロックされる場合があります。AIコーディングツールを使う場合は各プロバイダーの料金が発生することがあります。READMEの結果例は特定のローカル環境・ワークロードでの報告で、一般的な性能や互換性を示すものではありません。"
stars: 237
forks: 27
size_kb: 9609
commits_30d: 100
commits_90d: 100
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2133893819561017800"]
fetched_at: "2026-12-24T05:19:24.122097+00:00"
---

# Rustify

## 出来ること

- RustifyはRust Anything向けのデスクトップアプリです。既存リポジトリを選び、関数、CLIアプリ、HTTPサーバーをRustへ移植できます。元の処理を記録し、移植版をビルドして同じ入力を再生し、結果の差分を確認します。READMEにはPython、JavaScript、TypeScript、Go、Java、Rubyを移植元の言語として記載しています。

## 目的・背景

- 作者は、書き換えたコードがコンパイルできるだけでなく、利用者に同じ結果を返すか確認したいという目的でRustifyを作ったと説明しています。READMEの例では、記録したケースの一致数を確認できますが、結果は実行したワークロードと入力の範囲に限られます。

## 依存関係

- READMEに記載された必要環境は、Git、Cargo・Clippy・rustfmtを含むRustツールチェーン、および対象プロジェクトのランタイムです。AIコーディングツールを使う場合は、そのツールの設定済みCLIまたは利用者が用意するローカルアダプターを使います。

## 実行条件

- README記載の現行配布版はApple Silicon Mac向けです。Windows版とLinux版は予定とされています。macOS版0.4.1はad hoc署名で、公証されていないためmacOSにブロックされる場合があります。Rust移植の実行には、元プロジェクトのランタイムも必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustifyを開いてプロジェクトフォルダーを選び、元アプリを実行するコマンドを入力します。移植モードを選んで実行し、ワークロードと利用ツールを確認して承認します。Task onlyならモデルを起動せずTASK.mdと移植計画を確認できます。実際に移植した後は、レポートの再生一致数・ゲート・ベンチマークを確認し、生成コードをレビューしてから手動で切り替えます。

## 変更履歴

- 2026-12-24: 初回登録
