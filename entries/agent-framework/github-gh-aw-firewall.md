---
name: "Agentic Workflow Firewall (AWF)"
genre: "agent-framework"
url: "https://github.com/github/gh-aw-firewall"
repo: "github/gh-aw-firewall"
license: "MIT"
stars: 182
language: "TypeScript"
created: "2025-10-16"
updated: "2026-12-30"
forks: 94
open_issues: 38
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 74775
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、v0.25.21〜v0.25.39は課金に影響するバグのため廃止されています。これらのバージョンを使用中の場合は最新版への更新が案内されています。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138132588158177347"]
fetched_at: "2026-12-30T09:54:06.706513+00:00"
---

# Agentic Workflow Firewall (AWF)

## 出来ること

- コマンドをDockerサンドボックス内で実行し、Squidプロキシで送信HTTP/HTTPSのドメインを許可リストに制限します。APIプロキシのサイドカーがLLM APIキーを保持し、エージェントのプロセスに渡さない構成です。READMEにはドメイン・URL制御、DLPスキャン、APIプロキシ、ログ確認などの機能が挙げられています。

## 目的・背景

- エージェント型ワークフローの外向きネットワーク通信をドメイン許可リストで制御するためのネットワークファイアウォールです。GitHubのAgentic Workflowsに関する取り組みの一部として説明されています。

## 依存関係

- Docker 20.10以降とDocker Compose v2が必要です。ソースからビルドする場合はNode.js 22.0.0以降が必要です。

## 実行条件

- READMEではUbuntu 22.04以降または互換Linuxディストリビューション（x86_64、arm64）を要件として記載しています。例として `sudo awf --allow-domains github.com -- curl https://api.github.com` が示されています。GitHub Actions向けにはセットアップアクションの案内もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `sudo awf --allow-domains github.com -- curl https://api.github.com` を実行します。`--` でファイアウォールのオプションと実行コマンドを区切ります。ローカルインストールについては、インストーラーを独立して認証された経路で取得・確認すること、リリース版とチェックサムを確認して指定する方法が案内されています。

## 変更履歴

- 2026-12-30: 初回登録
