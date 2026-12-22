---
name: "Shardio Labs recipes"
genre: "model-serving"
url: "https://github.com/shardiolabs/recipes"
repo: "shardiolabs/recipes"
license: "Apache-2.0"
stars: 3
language: "HTML"
created: "2026-10-02"
updated: "2026-12-22"
forks: 0
open_issues: 2
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 715380
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるvLLMのparser・chat template修正、および17/24から23/24への改善は、提示されたREADMEでは確認できない。README記載のレシピ手順と測定値はリポジトリの説明であり、この確認では独立再現していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/edurdias/status/2135166036148121741"]
fetched_at: "2026-12-22T09:02:17.387702+00:00"
---

# Shardio Labs recipes

## 出来ること

- Keystoneで利用するモデル配備レシピを参照できる。READMEにはMuse-Glimmer-1.5-30Bを含む複数モデルの設定例がGPU VRAM別に掲載されている。

## 目的・背景

- READMEによると、各レシピはエンジン、モデル、GPUごとの配備設定で、対象ハードウェア、エンジンの正確なバージョン、モデルの固定リビジョン、実行コマンド、Keystoneで測定した数値を記載する構成。

## 依存関係

- README記載の手順ではKeystoneと、レシピで指定されたエンジンが必要。コンテナイメージやエンジンのパッチはレシピに含めず、Keystoneが利用者のインストール済みエンジンを実行する。

## 実行条件

- READMEの一般手順は、Keystoneをインストールして起動し、指定バージョンのエンジンを仮想環境にインストールして `keystone engine add <venv>` で登録した後、`keystone deploy model --file <recipe>/deployment.yaml` と `keystone start deployment <name> --wait` を実行するもの。個別レシピのハードウェア条件とコマンドは各レシピのREADMEを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Keystoneを導入・起動し、レシピ指定のエンジンを仮想環境に用意して登録する。次に `keystone deploy model --file <recipe>/deployment.yaml` で配備し、`keystone start deployment <name> --wait` で起動する。

## 変更履歴

- 2026-12-22: 初回登録
