---
name: "Omnigent"
genre: "agent-framework"
url: "https://github.com/omnigent-ai/omnigent"
repo: "omnigent-ai/omnigent"
license: "Apache-2.0"
stars: 11946
language: "Python"
created: "2026-06-11"
updated: "2026-12-26"
forks: 2049
open_issues: 2994
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 680024
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/kevinlu310/status/2136762185015775261"]
fetched_at: "2026-12-26T10:19:23.648777+00:00"
---

# Omnigent

## 出来ること

- Claude Code、Codex、Cursor、OpenCodeなどのエージェントを共通のオーケストレーション層で実行・管理するツールです。複数エージェントの併用、セッション共有、ポリシー設定、クラウドサンドボックスの利用をREADMEで案内しています。これらはREADMEに記載された機能説明であり、独立した実機検証はしていません。

## 目的・背景

- 異なるエージェントハーネスを共通の仕組みから切り替えたり組み合わせたりし、端末間でセッションを共有しながら運用することを目的としています。READMEはポリシーによる承認、支出上限、ツール制限も説明しています。

## 依存関係

- READMEではPython 3.12以上を要求しています。ブートストラップ導入にはuvとgitが必要です。コーディングハーネスのCLI導入にはNode.js 22 LTS以上とnpm、Web UIにはpnpmが必要と記載されています。利用するハーネスや連携先によって追加要件があります。

## 実行条件

- README記載の手動導入例は `uv tool install omnigent` または `pip install "omnigent"` です。Windowsではuvで導入でき、サーバー、Web UI、SDKベースのハーネスが利用可能とされています。一方、ネイティブのtmux/PTY端末ラッパーとファイルシステム・ネットワークのサンドボックス機能はWindowsでは利用できないとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタートでは、POSIX環境で `curl -fsSL https://raw.githubusercontent.com/omnigent-ai/omnigent/main/scripts/install_oss.sh | sh` を実行する方法を案内しています。手動導入ではPython 3.12以上を用意し、`uv tool install omnigent` を実行します。

## 変更履歴

- 2026-12-26: 初回登録
