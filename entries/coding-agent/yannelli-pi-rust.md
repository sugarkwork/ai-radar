---
name: "pi-rust"
genre: "coding-agent"
url: "https://github.com/yannelli/pi-rust"
repo: "yannelli/pi-rust"
license: "MIT"
stars: 115
language: "Rust"
created: "2026-10-12"
updated: "2026-12-29"
forks: 21
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 27366
archived: false
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2137443520239616190"]
fetched_at: "2026-12-29T01:59:44.270820+00:00"
---

# pi-rust

## 出来ること

- LLMプロバイダー向けストリーミングAPI、ツールを呼び出すagent loop、コーディングエージェントのCLIを提供する。READMEはupstream piとの設定・セッションファイル・RPC/JSONイベントの互換性を説明している。TypeScript拡張、skills、prompt templates、themes、pi packagesに対応し、拡張は組み込みQuickJSで実行する。

## 目的・背景

- READMEでは、TypeScript製upstream piの1:1 parityを目指すRust移植版と説明。日次のParity workflowでupstream piとの比較を行うとしているが、これはREADME上のプロジェクト説明であり、独立した互換性検証結果ではない。

## 依存関係

- READMEでは拡張実行に組み込みQuickJSを使い、通常はNode.jsなど別のJavaScriptランタイムが不要と説明。ネイティブnpm addonなどQuickJSで動かない拡張はNode実行モードが必要な場合がある。モデル利用には各プロバイダーのAPIキーまたは`/login`が必要。

## 実行条件

- README記載の配布・実行対象はLinux、Android（Termux、arm64またはx86_64）、macOS、Windows（PowerShell）。Homebrew経由のインストールはmacOSとLinux。詳細な手動導入やソースビルド条件はInstall文書を参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、`ANTHROPIC_API_KEY`等を設定するか`/login`を使い、作業ディレクトリで`pi`を起動する。例として`pi -p "Summarize src/main.rs"`、`pi --mode json -p "List the TODOs"`、`pi --mode rpc`、`pi @notes.md @screenshot.png "What changed?"`を掲載。パッケージ導入例は`pi install npm:<package>`。

## 変更履歴

- 2026-12-29: 初回登録
