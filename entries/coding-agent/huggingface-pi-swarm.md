---
name: "pi-swarm"
genre: "coding-agent"
url: "https://github.com/huggingface/pi-swarm"
repo: "huggingface/pi-swarm"
license: "Apache-2.0"
stars: 76
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-18"
forks: 10
open_issues: 2
commits_30d: 37
commit_cadence: "daily"
commits_90d: 37
size_kb: 5487
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134185478941286440"]
fetched_at: "2026-12-22T12:22:41.682147+00:00"
---

# pi-swarm

## 出来ること

- Pi上でコーディングタスクを複数メンバーに分担する拡張機能です。セッションのモデルが計画を作り、利用者が開始を承認します。メンバーは共有ボードで連携し、検証役が成果を確認します。READMEでは、Gitリポジトリ内ならメンバーごとにworktreeを使い、そうでなければ専用サブフォルダを使うと説明されています。

## 目的・背景

- コーディングタスクを小さなチームに分け、コーディネーター、作業メンバー、検証役がローカルボードを介して引き継ぐ仕組みとして説明されています。

## 依存関係

- Node.js 22.19以降、Pi 1.9以降が必要です。READMEの導入コマンドは `pi install git:github.com/huggingface/pi-swarm` です。Quickstartでは、llama.cppとQwen3.5-9B-GGUFを使う例が記載されています。

## 実行条件

- READMEのQuickstart例では、llama.cppでモデルサーバーを起動し、Piの `~/.pi/agent/models.json` に `llamacpp` providerを設定してから、プロジェクトフォルダで `pi --provider llamacpp --model qwen3.5-9b` を実行します。ホスト型モデルでもPiのproviderとmodelを指定して `/swarm` を実行できるとREADMEにあります。メンバーの作業場所制限はサンドボックスではなく、bashから起動したスクリプトやプログラムは隔離されないとREADMEが明記しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.19以降とPi 1.9以降を用意します。
2. `pi install git:github.com/huggingface/pi-swarm` を実行します。
3. READMEのQuickstartに従い、利用するモデルproviderをPiに設定してプロジェクトフォルダでPiを起動します。
4. `/swarm <目標>` を入力し、提案されたチームの開始を承認します。

## 変更履歴

- 2026-12-22: 初回登録
