---
name: "Swarm"
genre: "agent-framework"
url: "https://github.com/vitarb/swarm"
flags: ["unverified"]
risk_notes: "プレリリース版であり、1.0までにプロトコルや設定、CLI・MCP応答などが変更される可能性がある。READMEのベンチマークは各ワークフロー1回の実行による作者側の報告で、速度や費用の改善は一般化できない。"
repo: "vitarb/swarm"
stars: 0
forks: 0
open_issues: 0
size_kb: 5030
language: "Go"
created: "2026-12-17"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 80
commits_90d: 80
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/stretchcloud/status/2138000350200397891"]
fetched_at: "2026-12-29T23:31:59.620534+00:00"
---

# Swarm

## 出来ること

- 既存のコーディングアシスタントから、別のハーネスやモデルを使うワーカーへ作業を委譲できる。役割ごとにモデルや資源上限を設定し、複数マシンでの実行や、統合パッチとチェック結果の確認に対応する。`swarm top`や`swarm ui`で進行状況を確認できる。

## 目的・背景

- 既存のコーディングハーネスを使い続けながら、複数エージェントの作業を調整するためのオーケストレーション層。READMEは、ローカルモデルと外部モデルを組み合わせた作者側のベンチマークも掲載しているが、各ワークフローの実行は1回ずつ。

## 依存関係

- ワーカーを動かすマシンにはGit 2.40以上、cgroup v2を使うsystemd --user、bubblewrap、passtが必要。CodexやClaude CodeなどのワーカーCLIには、それぞれの認証や設定が必要で、各プロバイダーの利用上限が適用される。

## 実行条件

- READMEによる対応OSはLinuxのみで、x86-64とARM64に対応する。macOS対応は計画段階。信頼できるプロジェクトと管理下のマシンで利用し、開始前にプロジェクトのswarm.tomlを確認する。ワーカーはネットワーク、共有パッケージキャッシュ、設定済みのプロバイダーアカウントにアクセスできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxで利用するワーカーCLIにサインインし、READMEのインストール手順またはリンク先の手動導入手順に従う。ガイドに沿って接続するアシスタントを選択し、変更内容を確認する。信頼できるGitリポジトリでアシスタントを再起動し、swarm_statusの呼び出しを依頼して利用可能なワーカーを確認する。

## 変更履歴

- 2026-12-29: 初回登録
