---
name: "jillclimb"
genre: "coding-agent"
url: "https://github.com/openai/jillclimb"
repo: "openai/jillclimb"
license: "Apache-2.0"
stars: 388
language: "Rust"
created: "2026-12-16"
updated: "2026-12-21"
forks: 27
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31300
archived: false
flags: ["unverified"]
risk_notes: "READMEは実験的な初期公開プロジェクトで、正確性・セキュリティ・安定性を保証しないと明記しています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135052596088021284"]
fetched_at: "2026-12-21T21:25:02.809092+00:00"
---

# jillclimb

## 出来ること

- 公式READMEによると、jillclimbはプロセス内で信頼できないJavaScriptとWebAssemblyを実行するRustランタイムです。JavaScript用とWebAssembly用のライブラリを個別に組み込めるほか、JavaScriptからWebAssemblyを呼び出せます。ホストはストレージを提供し、I/O・時計・乱数へのアクセスを制御できます。また、実行燃料と使用中メモリに個別の予算を設定できます。

## 目的・背景

- 信頼できないJavaScriptおよびWebAssemblyを、ホストプロセス内で実行するためのランタイムとして説明されています。

## 依存関係

- READMEでは、ライブラリは`no_std`で、`core`とファーストパーティのクレートのみを使用すると説明されています。

## 実行条件

- Rustランタイムとして提供されています。ホストがストレージを用意し、I/O・時計・乱数へのアクセスを制御します。READMEに具体的なOS要件やビルド手順は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには具体的な導入・実行コマンドは記載されていません。組み込み例としてJavaScript用`tests/suites/host/example.rs`、WebAssembly用`tests/suites/willclimb/example.rs`、JavaScriptからWebAssemblyを呼び出す例として`extensions/wasm/lib.rs`が案内されています。

## 変更履歴

- 2026-12-22: 初回登録
