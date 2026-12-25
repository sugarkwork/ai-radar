---
name: "Prompt flow"
genre: "eval"
url: "https://github.com/microsoft/promptflow"
flags: ["unverified"]
risk_notes: "READMEは、Microsoft FoundryおよびAzure Machine Learning上のPrompt flowが2027年4月20日に廃止予定で、新規開発には推奨されないとしています。Prompt flowのコンテナイメージはセキュリティ更新を含む更新を受けておらず、廃止後は関連機能やイメージが利用できなくなると記載されています。"
repo: "microsoft/promptflow"
stars: 11299
forks: 1123
open_issues: 71
size_kb: 173658
language: "Python"
created: "2023-06-30"
updated: "2026-11-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Karloeb0/status/2133325043530977472"]
fetched_at: "2026-12-25T23:32:29.216753+00:00"
---

# Prompt flow

## 出来ること

- LLM、プロンプト、Pythonコード、その他のツールをつないだ実行可能なフローを作成し、デバッグやLLMとのやり取りのトレースを行えます。データセットを使ったフローの品質・性能評価や、テスト・評価のCI/CDへの統合もREADMEに記載されています。

## 目的・背景

- LLMアプリの構想・試作からテスト、評価、本番デプロイや監視までの開発サイクルを支援するツール群として説明されています。READMEは新規開発への利用を推奨しておらず、既存のPrompt flowアプリケーションやデプロイの移行を案内しています。

## 依存関係

- ローカル環境での導入例として、`promptflow`と`promptflow-tools`をpipでインストールする手順がREADMEにあります。

## 実行条件

- READMEではPython 3.9以上3.11以下を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install promptflow promptflow-tools`でパッケージを導入し、`pf flow init --flow ./my_chatbot --type chat`でチャット用フローを作成します。続いて、OpenAIまたはAzure OpenAIの接続情報を`pf connection create`で設定し、`pf flow test --flow ./my_chatbot --interactive`で対話実行します。APIキーを含む接続設定が必要な例です。

## 変更履歴

- 2026-12-25: 初回登録
