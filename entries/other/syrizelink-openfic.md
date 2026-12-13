---
name: "OpenFic"
genre: "other"
url: "https://github.com/syrizelink/OpenFic"
repo: "syrizelink/OpenFic"
license: "Apache-2.0"
stars: 1332
language: "Python"
created: "2026-06-28"
updated: "2026-12-11"
forks: 151
open_issues: 46
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 91
size_kb: 82038
archived: false
flags: ["unverified"]
risk_notes: "機能・効果は公式READMEの説明であり、独立した動作確認や実用性・再現性は未確認。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/bkdgiffug/status/2121472695174860931"]
fetched_at: "2026-12-13T19:26:21.916543+00:00"
---

# OpenFic

## 出来ること

- 公式READMEでは、小説向けのAI統合型執筆ツールとして、設定・キャラクター・ワークフローの構築、Agentとの協調執筆、ベクトル検索を使った過去情報の検索などを説明している。これらはREADMEに記載された機能説明で、独立検証はしていない。

## 目的・背景

- READMEは、長編小説で世界観・人物・伏線・章の情報を管理し、Agentを執筆工程に合わせる用途を挙げている。また、一文から小説全体を自動生成する用途には向かないとしている。

## 依存関係

- README記載のPython pip導入ではPython 3.12以降が必要。Docker利用時の追加要件や、外部モデル利用時の条件はこのREADME抜粋では確認できない。

## 実行条件

- READMEはDocker、Python pip、デスクトップアプリの利用方法を案内している。モデル提供元やAPI互換モデルを利用できる旨の説明もあるが、モデルごとの設定・利用条件はこのREADME抜粋では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker: `docker run -d -p 8000:8000 -v "openfic:/data" --name openfic ghcr.io/syrizelink/openfic:latest` を実行する。Python pip: Python 3.12以降を用意し、`pip install openfic` の後に `openfic serve` を実行する。これは公式README掲載の手順で、実行による再現確認はしていない。

## 変更履歴

- 2026-12-13: 初回登録
