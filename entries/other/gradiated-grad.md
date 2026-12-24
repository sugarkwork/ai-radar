---
name: "grad"
genre: "other"
url: "https://github.com/Gradiated/grad"
repo: "Gradiated/grad"
license: "MIT"
stars: 1676
language: "Python"
created: "2026-11-26"
updated: "2026-12-24"
forks: 101
open_issues: 32
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25639
archived: false
flags: ["unverified"]
risk_notes: "READMEはベータ版と明記し、API、CLIフラグ、レシピがリリース間で変更される可能性を説明しています。READMEの効果・費用に関する記述は作者側の説明で、独立した実測としては確認していません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2133815776855601662"]
fetched_at: "2026-12-24T13:31:42.226835+00:00"
---

# grad

## 出来ること

- READMEによると、gradはタスク特化モデルを作るためのオープンソースのポストトレーニングスタックです。CLIで学習ジョブを管理し、レシピを使ってデータからモデルを学習できます。ローカルUI、Kubernetesでのセルフホスト、Gradiatedのサービス利用が案内されています。

## 目的・背景

- 本番トレースなどのデータを使い、ルーティング、分類、意思決定、埋め込みなどの用途向けに小規模モデルを作ることを目的としてREADMEで説明しています。性能や費用に関する比較は作者側の主張で、ここでは独立検証済みの結果として扱いません。

## 依存関係

- READMEのクイックスタートはHomebrewによるCLI導入とGradiatedへのログインを案内しています。セルフホストの説明にはPostgres、S3、Kubernetesへの言及があります。詳細な依存バージョンはこのREADME抜粋から確認できません。

## 実行条件

- クイックスタートでは `brew install gradiated/tap/grad` でCLIを導入し、`grad login` でサインインします。データセットを取り込み、`grad train --plan` で設定・推定費用を確認してから学習を実行し、`grad deploy` または成果物のダウンロードで利用します。READMEはベータ版で、CLIやAPI等が変更される可能性を明記しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `brew install gradiated/tap/grad` でCLIを導入。2. `grad login` でサインイン。3. `grad datasets import hf gradiated/yoda --split train` で例のデータセットを取り込む。4. `grad train --plan --dataset yoda --name yoda --recipe sft --model qwen/qwen3.5-0.8b --batch-size 8 --epochs 2 --thinking off` で学習設定を確認。5. `grad train` に同じ学習条件と `--max-cost-usd 1 --wait` を付けて学習。6. `grad deploy yoda@latest` でデプロイするか、`grad artifacts download yoda@latest --output ./yoda` で成果物を取得します。

## 変更履歴

- 2026-12-24: 初回登録
