---
name: "Nuwax"
genre: "agent-framework"
url: "https://github.com/nuwax-ai/nuwax"
repo: "nuwax-ai/nuwax"
license: "Apache-2.0"
stars: 933
language: "TypeScript"
created: "2025-07-09"
updated: "2026-12-26"
forks: 194
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 66581
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるGLM-4.7の無料利用、自動コメント返信、Token消費削減、仮想工位による安全性や「90%節約」は、添付READMEでは確認できない。投稿者の説明として扱い、READMEで確認された機能・効果とは区別する。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2131409668329365835"]
fetched_at: "2026-12-27T15:56:30.038500+00:00"
---

# Nuwax

## 出来ること

- READMEはNuwaxをプライベートなAgentic AIソリューションの構築・デプロイ用として説明し、Model、Knowledge、Data Table、Plugin、Workflow、MCP、Skill等の構成要素を挙げている。メインサービスに加え、任意でAgent Computer（Sandbox）を別サーバーに配置し、設定した接続先を使う構成も案内されている。

## 目的・背景

- 自社向けのAgentic AI環境を構築してデプロイするためのプロジェクト。投稿者は自媒体のコメント返信などへの利用を述べているが、その具体的な自動化機能は添付READMEから確認できない。

## 依存関係

- README記載のローカルサービス導入にはDockerとDocker Compose V2が必要。Agent Computer（Sandbox）を別途配置する場合も、各サーバーにDockerとDocker Compose環境が必要とされている。

## 実行条件

- READMEのシステム要件は4コア・RAM 8GB以上。Linuxはx86_64またはARM64でUbuntu 22.04 LTSを推奨し、macOSはIntel・Apple Silicon対応、macOS 10.15以降としている。Windows 10/11は「support coming soon」と記載。ほかのLinux版は十分にテストされていないとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. DockerとDocker Compose V2環境を用意する。2. READMEが案内する公式インストール文書に従ってメインサービスを導入する。3. 必要ならAgent Computer（Sandbox）を配置し、メインサービスに接続先を設定する。導入後の管理例として `./nuwax-cli docker-service start`、状態確認に `./nuwax-cli docker-service status` が示されている。

## 変更履歴

- 2026-12-27: 初回登録
