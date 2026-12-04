---
name: "Plandex"
genre: "coding-agent"
url: "https://github.com/plandex-ai/plandex"
repo: "plandex-ai/plandex"
license: "MIT"
stars: 15932
language: "Go"
created: "2023-10-24"
updated: "2025-10-03"
forks: 1190
open_issues: 71
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 56802
archived: false
flags: ["unverified"]
risk_notes: "READMEではPlandex Cloudは2025-10-03時点で終了に向けて移行中で新規利用者を受け付けていないと記載。ローカル／セルフホスト利用にはDockerとモデル提供元のAPIキー等が必要とされるが、詳細な対応条件は各リンク先資料で確認が必要。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/DivyanshT91162/status/2126368509110477019"]
fetched_at: "2026-11-28T23:37:49.978155+00:00"
---

# Plandex

## 出来ること

- 大規模なコーディング作業を複数段階に分けて計画・実行し、多数のファイルにまたがる変更を扱う。READMEは最大200万トークンのコンテキスト、tree-sitterによるプロジェクトマップ生成、変更をプロジェクトファイルから分離してレビューする累積diffサンドボックス、コマンド実行の制御、自動デバッグ、複数モデル提供元の利用を説明している。これらはREADME記載の機能説明であり、独立した実測ではない。

## 目的・背景

- 大規模なプロジェクトや複雑な変更でも、AIによる編集を確認しながら進められるターミナル中心の開発ワークフローを提供する。自律実行から段階的なレビューまで、作業に合わせて制御できるとREADMEは説明している。

## 依存関係

- モデル利用には、利用するモデル提供元のアカウントやAPIキーが必要。READMEはOpenRouterのほか、Anthropic、OpenAI、Google、オープンソース提供元のモデル利用を挙げている。ローカル／セルフホストモードにはDockerを使う方法が案内されている。

## 実行条件

- CLIはターミナルで利用する。WindowsではWSLが必要で、READMEはWindows CMDおよびPowerShellでは正しく動作しないと記載している。ローカル／セルフホストモードの具体的な環境要件は、READMEからリンクされたクイックスタートを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール方法は `curl -sL https://plandex.ai/install.sh | bash`。インストール後、作業対象のプロジェクトディレクトリに移動して `plandex` を起動する。セルフホストの場合はローカルモードのクイックスタートを参照し、使用するモデル提供元のAPIキーを設定する。

## 変更履歴

- 2026-12-04: 初回登録
