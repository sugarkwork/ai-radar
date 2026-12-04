---
name: "twinny"
genre: "coding-agent"
url: "https://github.com/twinnydotdev/twinny"
repo: "twinnydotdev/twinny"
license: "MIT"
stars: 3712
language: "TypeScript"
created: "2023-08-21"
updated: "2026-11-30"
forks: 247
open_issues: 67
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 68118
archived: false
flags: ["unverified"]
risk_notes: "利用者が入力・出力に使える自然言語と日本語対応は、添付READMEでは確認できません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120416544815718489"]
fetched_at: "2026-12-01T22:15:59.782315+00:00"
---

# twinny

## 出来ること

- VS Code上でコード補完、インライン編集、コードとのチャット、コードレビュー、コミットメッセージ作成などを利用できます。実験的なエージェントモードでは、モデルがワークスペース内のファイルを読み、検索・編集し、コマンドを実行します。READMEによると、各ステップは返信に表示され、コマンドは利用者が許可するまで実行を求めます。ワークスペースのキーワード・ベクトル検索機能もあります。

## 目的・背景

- 利用者が選んだモデルサーバーで動作する、ネットワーク内にとどまることを掲げたVS Code向けAIコーディングアシスタントです。READMEでは、テレメトリーなし、サインイン不要と説明されています。

## 依存関係

- VS Code 1.93以降とモデルサーバーが必要です。READMEではOllama、LM Studio、llama.cppなどのローカルサーバー、OpenAI互換サーバー、対応するホスト型API、チーム用gatewayを挙げています。

## 実行条件

- READMEの最短手順は、Marketplaceからtwinnyをインストールし、モデルサーバーを起動して利用モデルを選び、VS Codeで入力する流れです。初回起動時にOllama、LM Studio、llama.cppを既定ポートで検出すると説明されています。チーム用gatewayを使う場合はREADME記載の `npx twinny-server quickstart` でセットアップできます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VS Code 1.93以降にMarketplaceからtwinnyをインストールします。Ollama、LM Studio、llama.cppなどのモデルサーバーを起動し、twinnyで利用モデルを選びます。エディターに入力すると補完候補が表示され、サイドバーからチャットを利用できます。

## 変更履歴

- 2026-12-04: 初回登録
