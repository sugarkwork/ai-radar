---
name: "Agent Studio"
genre: "eval"
url: "https://github.com/a2sys-ai/agent-studio"
repo: "a2sys-ai/agent-studio"
flags: ["unverified"]
risk_notes: "READMEは初期段階のプロジェクトで、リリース間に機能や設定が変わる可能性があるとしている。機能・効果は公式READMEの説明であり、独立した動作確認はしていない。"
stars: 30
forks: 6
open_issues: 0
size_kb: 10796
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Pa3ck3/status/2135159692020023393"]
fetched_at: "2026-12-22T00:00:40.468474+00:00"
---

# Agent Studio

## 出来ること

- 公式READMEの説明では、ベンチマークタスクセット上でエージェントを実行してタスクごとのスコアを得られる。試行のモデル呼び出し・ツール呼び出しをトレースで確認し、完了した試行を任意のステップから分岐して、指示・ツール結果・モデルを変更して再実行できる。実験の実行結果、コスト、タスクごとの結果を比較できる。これらはREADMEに記載された機能で、独立した実測結果ではない。

## 目的・背景

- エージェントの失敗箇所をトレースから調べ、変更を加えた再実行やベンチマーク比較を通して改善を試すためのセルフホスト型ツールとして説明されている。

## 依存関係

- Docker ComposeのクイックスタートにはGitとDocker、Docker Compose v2.24.0以降が必要。ベンチマーク実行にはComposeインストールに含まれる単一ノードk3sを有効にする手順があり、モデルプロバイダーのAPIキーも設定する。

## 実行条件

- README記載のCompose手順では、初期管理者のメールアドレスと12文字以上のパスワードを.envに設定する。GitHubのタスク定義やブランチ一覧を読み込むため、読み取り専用GitHubトークンの設定も案内されている。サンプルタスクのイメージはlinux/amd64のみで、arm64ではamd64エミュレーションが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/a2sys-ai/agent-studio.git agent-studio` と `cd agent-studio` を実行し、`cp deploy/compose/.env.example deploy/compose/.env` で設定ファイルを作成する。`.env`に`INITIAL_ADMIN_EMAIL`、`INITIAL_ADMIN_PASSWORD`（12文字以上）、読み取り専用の`GITHUB_TOKEN`を設定してから、`docker compose -f deploy/compose/compose.yaml up -d`を実行する。ベンチマーク実行には`.env`へ`STUDIO_RUNS=k3s`を追加して再起動し、画面のSettingsからモデルプロバイダーのAPIキーを登録する。ExperimentsのSample experimentでAdd runsを選び、`sample-terminus-2`、`sample-fix-git`、モデルを指定してStartする。

## 変更履歴

- 2026-12-22: 初回登録
