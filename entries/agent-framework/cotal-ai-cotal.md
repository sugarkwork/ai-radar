---
name: "Cotal"
genre: "agent-framework"
url: "https://github.com/Cotal-AI/Cotal"
repo: "Cotal-AI/Cotal"
license: "Apache-2.0"
language: "TypeScript"
archived: false
stars: 436
forks: 58
open_issues: 576
size_kb: 766131
created: "2026-06-02"
updated: "2026-12-23"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135412683948372284"]
fetched_at: "2026-12-23T03:13:11.604594+00:00"
---

# Cotal

## 出来ること

- 公式READMEによると、別々のアプリケーションやマシン上のAIエージェント・ソフトウェアサービスを共有スペースにつなぎ、相手の探索、チャンネルへのメッセージ送信、レビュー依頼、サービス呼び出しを行えます。エージェント同士、監督役とワーカー、人の確認を含むワークフローなどの構成を選べます。READMEは実装について、NATS + JetStream上で動くTypeScript実装で、CLI、アプリケーションコネクター、プロセスマネージャー、永続ワークフロー、観測ツールを含むと説明しています。

## 目的・背景

- READMEでは、複数のアプリやマシンにいるエージェント間の作業連携を共有スペースで行い、プロジェクトや権限をスペースごとに分ける用途が説明されています。

## 依存関係

- README記載の実行要件は、npmを使う場合はNode.js 22.10以降です。実装はNATS + JetStream上で動くとされています。

## 実行条件

- READMEには、Cotal Cloudを利用する方法と、自分のマシンで動かす方法が記載されています。Windows、またはNode.js 22.10以降が既にある環境ではnpmを使えます。macOS/Linuxでディストリビューション提供のNodeを使う場合、npmの既定のグローバルprefixがroot所有のことがあるため、ユーザー所有のprefixとPATHを設定するかシェルインストーラーを使うよう案内されています。RHEL、AlmaLinux、Rocky Linux 9ではシェルインストーラー実行前に`sudo dnf install tar`が必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 自分のマシンでセットアップする場合、README記載のシェルインストーラーは`curl -fsSL https://get.cotal.ai | sh`です。対話式セットアップでLocalを選ぶとローカルのスペースを構成します。npmを使う場合は`npm install -g cotal-ai`の後に`cotal setup`を実行します。セットアップ後に後から起動する場合は、プロジェクトフォルダーで`cotal up`、続けて`cotal spawn`を実行します。READMEはインストーラースクリプトを事前に読む方法と、`| sh -s -- --dry-run`でプレビューする方法も案内しています。

## 変更履歴

- 2026-12-23: 初回登録
