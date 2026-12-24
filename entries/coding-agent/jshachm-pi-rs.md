---
name: "pi-rs"
genre: "coding-agent"
url: "https://github.com/jshachm/pi-rs"
repo: "jshachm/pi-rs"
license: "MIT"
stars: 542
language: "Rust"
created: "2026-03-04"
updated: "2026-03-05"
forks: 57
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 148
archived: false
flags: ["unverified"]
risk_notes: "README内のcloneコマンドは `yourusername/pi-rs` を参照しており、対象リポジトリのURLと一致しません。README記載の約8 MBのバイナリサイズと約9 MBの実行時メモリは、測定条件や独立した検証が示されていない作者記載値です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135631636108611659"]
fetched_at: "2026-12-24T05:23:56.758835+00:00"
---

# pi-rs

## 出来ること

- Rust製のターミナルAIコーディングアシスタント。READMEにはOpenAI、Anthropic、Google、Moonshot、Ollama、Azure OpenAI、Mistral、Groqのプロバイダー対応、組み込みファイル操作ツール、JSONL形式の分岐対応セッション、カスタムスキル、ratatuiによるTUI、自動コンテキスト圧縮、拡張システムが記載されています。

## 目的・背景

- READMEでは、pi-coding-agentに着想を得た軽量なRust製の対話型コーディングアシスタントと説明されています。バイナリサイズ約8 MB、実行時メモリ約9 MBという値も記載されていますが、測定条件や独立検証は示されていません。

## 依存関係

- READMEで明示されているものは、TUIのratatui、CLI引数解析のclap、およびソフトウェアパッケージ管理ツールepkgです。ソースからのビルドにはCargoを使います。

## 実行条件

- READMEの手順は、Rust/Cargo環境で `cargo build --release` によりソースをビルドし、実行時に利用するプロバイダーのAPIキー等を環境変数またはCLI引数で設定するものです。Ollamaでは `OLLAMA_BASE_URL` も設定可能です。READMEはOS別の対応状況や必要なRust/Cargoのバージョンを明記していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリを取得して `cargo build --release` を実行します。利用するプロバイダーのAPIキーを設定し、生成された `target/release/pi` に `--model` と初期メッセージを渡して起動します。READMEのclone例は `https://github.com/yourusername/pi-rs.git` となっており、対象リポジトリのURLとは一致しないため、取得先は対象リポジトリの公式URLで確認してください。

## 変更履歴

- 2026-12-24: 初回登録
