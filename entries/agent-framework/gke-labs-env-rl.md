---
name: "Env-RL"
genre: "agent-framework"
url: "https://github.com/gke-labs/env-rl"
repo: "gke-labs/env-rl"
license: "Apache-2.0"
stars: 255
language: "Go"
created: "2026-10-20"
updated: "2026-12-22"
forks: 34
open_issues: 74
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11497
archived: false
flags: ["unverified"]
risk_notes: "READMEはalpha APIで、v1.0まで変更される可能性があると記載。投稿にある「100万同時サンドボックスを28秒未満で起動」などの性能主張は、提示されたREADMEでは確認できない。実行条件や依存関係の詳細は提示されたREADME抜粋だけでは確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/stretchcloud/status/2135091936809668661"]
fetched_at: "2026-12-22T08:55:31.717943+00:00"
---

# Env-RL

## 出来ること

- READMEによると、強化学習の学習器、評価ハーネス、エージェントフレームワークからgRPC、HTTP/MCP、Python SDK、Go SDKを介してサンドボックス群を作成・操作できる。各環境はgVisorで分離され、コマンド実行、出力ストリーミング、ファイル転送に対応する。環境のサスペンドでチェックポイントを作成し、次のゲスト呼び出しで再開する。

## 目的・背景

- RLの学習・評価やエージェント実行で使う、状態を保持するリモートサンドボックス環境を提供する。READMEでは、サスペンド時にワーカーを解放し、派生テンプレートではオブジェクトストレージ上のスナップショットから起動してコールドブートを省く仕組みを説明している。

## 依存関係

- READMEはAgent Substrate上で動作し、各環境にgVisor actorとate-env-guestを使うと説明している。詳細な依存バージョンは提示されたREADME抜粋では確認できない。

## 実行条件

- READMEには、呼び出し側がgRPC、HTTP/MCP、PythonまたはGo SDKを利用できるとある。Kubernetesの直接管理は不要と説明されている。具体的なクラスター構成や必要な権限などの実行条件は、提示されたREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME抜粋には具体的な導入・実行コマンドがないため、再現可能な最短手順は記載しない。

## 変更履歴

- 2026-12-22: 初回登録
