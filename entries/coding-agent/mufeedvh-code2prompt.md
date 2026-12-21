---
name: "Code2Prompt"
genre: "coding-agent"
url: "https://github.com/mufeedvh/code2prompt"
flags: ["unverified"]
risk_notes: "トークン数はファイル別集計とテンプレートの概算で、完成したプロンプト全体の再トークン化は行わない。JSON出力の外枠は推定に含まれない。対応OSの一覧と自然言語別の対応条件はREADMEでは不明。"
repo: "mufeedvh/code2prompt"
stars: 7795
forks: 459
open_issues: 29
size_kb: 8773
language: "Rust"
created: "2024-03-09"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134613334263730422"]
fetched_at: "2026-12-20T23:58:11.492670+00:00"
---

# Code2Prompt

## 出来ること

- コードベースをLLM向けの単一プロンプトに整形する。対話型TUI、globと.gitignoreによるファイル選別、Handlebarsテンプレート、トークン数の推定、Gitの差分・ログ・ブランチ比較の取り込みを提供する。Python SDK、ローカルMCPサーバー、Codex向けに導入可能なエージェントスキルも案内されている。

## 目的・背景

- 複数のソースファイルをLLMに渡す際のコンテキスト準備を支援する。READMEでは、エージェントが関数・クラスのコンパクトなマップを確認して関連ソースとテストを読む用途も説明している。

## 依存関係

- ソースビルドにはGit、Rust、Cargoが必要。CLIはCargo、Homebrew、配布バイナリから導入可能。Python SDKはcode2prompt-rsとしてpipで導入する。Waylandでのクリップボード連携には任意のwayland機能を有効化する。

## 実行条件

- 対象ディレクトリを指定してCLIを実行する。標準出力が既定で、-cでクリップボードにコピーできる。エージェントスキルの導入ではCLIは別途インストールする。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargoで `cargo install code2prompt` を実行し、対象ディレクトリで `code2prompt .` を実行する。ファイルに保存する場合は `code2prompt path/to/project --output-file prompt.txt` を使用する。

## 変更履歴

- 2026-12-21: 初回登録
