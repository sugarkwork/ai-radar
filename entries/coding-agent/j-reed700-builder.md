---
name: "Builder"
genre: "coding-agent"
url: "https://github.com/J-Reed700/builder"
repo: "J-Reed700/builder"
stars: 1
forks: 0
open_issues: 1
size_kb: 6501
language: "Rust"
created: "2026-09-10"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2135265839645335692"]
fetched_at: "2026-12-22T12:58:47.451883+00:00"
---

# Builder

## 出来ること

- ローカル優先のコーディングエージェント。リポジトリの調査、ファイル編集、承認済みコマンドの実行、会話の再開・巻き戻しに対応するとREADMEは説明する。端末とブラウザーから利用でき、Ollama、LM Studio、llama.cpp、vLLM、OpenAI互換エンドポイント、Gemini、OpenAI、Claudeに接続できるとしている。

## 目的・背景

- 長時間の開発作業向けに、会話履歴の永続化、リポジトリ検索、モデル接続失敗時の復旧を提供する設計。READMEによると、結果が不明な中断済みツールは自動再実行せず、確認を要求する。シェルコマンドはBuilderプロセスの権限で実行され、OSサンドボックスではない。SQLiteデータとツール出力は平文で保存され、関連する内容は設定したモデル接続先へ送信される。

## 依存関係

- Rust 1.95以上とGitが必要。Linuxではディストリビューションに応じたネイティブビルドツールも必要。モデル接続先を設定する。

## 実行条件

- READMEはLinux向けの導入例とWindows向けのcargo install手順を示す。設定は通常 ~/.config/builder に置く。--home または BUILDER_HOME で保存先を変更できる。既定では変更前に承認を求める。プロジェクトは初期段階とされ、作業領域のバージョン管理とコマンドの確認が推奨されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- RustとGit、必要なビルドツールを用意し、git clone https://github.com/J-Reed700/builder.git、cd builder、./install.sh を実行する。Windowsでは cargo install --path . --locked を使用する。設定ファイル ~/.config/builder/config.toml に default_profile = "local" と [profiles.local] の base_url、model を設定する。builder doctor で接続先の機能を確認し、対象プロジェクトで builder を起動する。

## 変更履歴

- 2026-12-22: 初回登録
