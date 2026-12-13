---
name: "OpenShell"
genre: "agent-framework"
url: "https://github.com/ai-openshell/openshell"
repo: "ai-openshell/openshell"
license: "Apache-2.0"
stars: 22436
language: "Rust"
created: "2026-02-24"
updated: "2026-12-13"
forks: 2206
open_issues: 933
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 120071
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/RoundtableSpace/status/2121464390503321832"]
fetched_at: "2026-12-13T17:23:35.519822+00:00"
---

# OpenShell

## 出来ること

- 公式READMEは、OpenShellを自律型AIエージェント向けのランタイムとして説明しています。READMEによると、各エージェントを隔離サンドボックスで実行し、ファイルアクセス・システムコール・ネットワーク接続をポリシーで制御します。また、実資格情報をエージェントに見せず、承認済みエンドポイント宛てのリクエストに資格情報を追加するとしています。これらはREADMEに記載された機能説明で、独立した実測結果ではありません。

## 目的・背景

- READMEは、エージェントにファイル読み取り、パッケージ導入、API呼び出し、資格情報の利用を許可しつつ、データ・秘密情報・ネットワークへの無制限アクセスを避けることを目的として挙げています。ポリシー変更前には形式検証で新たに許可されるアクセスのリスクを確認し、人によるレビューに回すと説明しています。

## 依存関係

- Quickstartの前提としてDocker、Podman、またはホスト仮想化が必要です。READMEはCLIとローカルゲートウェイをインストーラーがセットアップすると説明しています。

## 実行条件

- READMEに記載された対応環境はLinux、Apple Silicon搭載Mac、または実験的対応のWindows（WSL 2）です。ネイティブWindows向けには別途ビルド・ランタイムガイドが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstart: `curl -LsSf https://raw.githubusercontent.com/ai-openshell/openshell/main/install.sh | sh` を実行し、続けて `openshell sandbox create --name demo` を実行します。READMEによると、既定のサンドボックスイメージは最小構成のUbuntuで、エージェントは含まれません。エージェントの実行にはREADMEから案内される「Run Your First Agent」手順を参照します。この手順の実機での動作は未確認です。

## 変更履歴

- 2026-12-13: 初回登録
