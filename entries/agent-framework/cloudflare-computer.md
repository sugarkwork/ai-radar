---
name: "Cloudflare Computer"
genre: "agent-framework"
url: "https://github.com/cloudflare/computer"
repo: "cloudflare/computer"
license: "MIT"
stars: 10675
language: "TypeScript"
created: "2026-06-05"
updated: "2026-12-30"
forks: 643
open_issues: 26
commits_30d: 29
commit_cadence: "daily"
commits_90d: 100
size_kb: 11504
archived: false
flags: ["unverified"]
risk_notes: "投稿はLinuxコンテナ環境を機能として紹介していますが、READMEではContainerBackendを実験的で本番利用に不適としています。パッケージ全体が一律に同じ状態ではなく、安定性はコンポーネントごとに異なります。投稿にあるMuseとの接続設定やクラウド費用の具体条件は、添付READMEでは確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/lwssfxhj/status/2138963020252315736"]
fetched_at: "2027-01-01T18:16:10.509329+00:00"
---

# Cloudflare Computer

## 出来ること

- Durable Object内のSQLiteを正本とする仮想ファイルシステムを提供します。実行バックエンドとして、FUSEマウントを使うContainer、Dynamic Worker上のIsolate shell、ECMAScriptモジュールを実行するCodemodeをREADMEが説明しています。MCPの利用例もあります。

## 目的・背景

- ファイルシステムと実行環境を組み合わせ、Workerのワークスペースとして利用するプロジェクトです。READMEでは、永続ワークスペースを使うエージェント例や、各バックエンドを比較する例を紹介しています。

## 依存関係

- 公開面はCloudflare WorkersおよびDurable Objectsを基盤とします。READMEは各パッケージのREADMEにインストール手順と依存関係の詳細があると案内していますが、添付されたルートREADMEだけでは具体的なバージョン要件は確認できません。

## 実行条件

- バックエンドごとに実行方式が異なります。ContainerはLinuxコンテナ内でcomputerdとFUSEを利用し、Isolate shellとCodemodeはDynamic Worker上で実行します。READMEはContainer、Worker shellなど一部を実験的コンポーネントとして挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは`@cloudflare/computer`をインストールし、該当パッケージのREADMEにある手順と例に従うよう案内しています。ルートREADMEだけでは具体的な導入コマンドや設定値を確認できません。

## 変更履歴

- 2027-01-01: 初回登録
