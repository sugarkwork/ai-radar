---
name: "NVIDIA Open Computer Agent (NOCA)"
genre: "agent-framework"
url: "https://github.com/NVIDIA/NOCA"
repo: "NVIDIA/NOCA"
stars: 1207
forks: 135
open_issues: 14
size_kb: 95605
language: "Python"
created: "2026-07-21"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 59
commits_90d: 90
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/yuma_1_or/status/2134505986580992283"]
fetched_at: "2026-12-20T07:22:30.946528+00:00"
---

# NVIDIA Open Computer Agent (NOCA)

## 出来ること

- 公式READMEによると、NOCAはデスクトップアプリ、ブラウザ、ターミナルを対象にAIエージェントの実験を行うためのツールキット。CLIから複数のVMとエージェント用サンドボックスを管理し、タスクの開始・監視を行う。エージェントは計画、ツール実行、結果評価を担う役割で構成され、計画と実行に異なるOpenAI互換エンドポイントを設定できる。ツール承認や入力要求を通じて実行中に確認・フィードバックでき、実行イベントや状態を記録して調査できる。これらはREADMEが説明する機能であり、個別環境での実用性や結果を独立に確認したものではない。

## 目的・背景

- 公式READMEは、デスクトップアプリ、ブラウザ、シェルを横断するエージェントの動作と失敗例を調べる研究・評価用途を掲げている。セキュリティ制御、計画と実行、モデル構成の比較、タスク分析を研究対象として挙げる。READMEではNOCAを実験的なツールキットと説明している。

## 依存関係

- READMEの構成説明では、エージェントはNVIDIA OpenShellサンドボックス内で動作し、ターゲットマシンとは分離される。CLIがターゲットVM（MultipassまたはSSH経由の既存マシン）を用意し、エージェント用サンドボックスと接続する。モデル重みは同梱されず、利用者が設定したOpenAI互換エンドポイントを使う。

## 実行条件

- READMEの説明では、CLIを実行してターゲットVMを用意し、ターゲット側でコンピューター、ブラウザ、ターミナルのサービスを起動する。CLIがエージェントイメージからOpenShellサンドボックスを作成し、エージェントがHTTPS経由でターゲット側サービスを呼び出す。エージェントイメージは`ghcr.io/nvidia/noca`として公開され、CLIがサンドボックス作成時に取得・検証すると記載されている。具体的なセットアップ手順はREADMEからリンクされたQuick Startに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはQuick Startに従い、NOCAをセットアップして最初のタスクを実行し、回答と記録されたアクションを確認する流れを案内している。続いてrepeatable examplesからタスクを選び、各例の説明にあるプロンプト、入力ファイル、セットアップ、モデル設定、期待結果を参照する。README本文だけではセットアップの具体的なコマンドまでは確認できない。

## 変更履歴

- 2026-12-20: 初回登録
