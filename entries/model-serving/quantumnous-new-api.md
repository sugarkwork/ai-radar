---
name: "New API"
genre: "model-serving"
url: "https://github.com/QuantumNous/new-api"
repo: "QuantumNous/new-api"
license: "AGPL-3.0"
stars: 54114
language: "Go"
created: "2023-11-10"
updated: "2026-12-23"
forks: 13262
open_issues: 1324
commits_30d: 96
commit_cadence: "daily"
commits_90d: 100
size_kb: 104819
archived: false
flags: ["unverified"]
risk_notes: "Museとの具体的な接続手順、設定値、および投稿者が述べる導入のしやすさは、提示されたREADMEでは確認できない。上流サービスのAPIキー・アカウント・利用権限は利用者が正当に取得する必要があり、モデルAPIの費用は別途発生しうる。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mnscz133680/status/2135772606582386718"]
fetched_at: "2026-12-24T04:21:01.777433+00:00"
---

# New API

## 出来ること

- 公式READMEによると、New APIはアプリ、エージェント、チーム向けのセルフホスト型AIゲートウェイ。OpenAI Chat Completions／Responses、Anthropic Messages、Gemini APIなどのインターフェースを提供し、上流サービスへの接続、モデルマッピング、チャネルの優先度・重み・再試行、アクセス制御、利用量ログや費用管理を設定できる。機能はチャネル、上流モデル、変換経路に依存し、プロトコル間でツールやフィールドが完全には対応しない場合がある。

## 目的・背景

- 複数の上流モデルサービスを接続し、クライアント側の接続先をまとめて管理するセルフホスト型ゲートウェイ。公式READMEは、チームで許可済みのモデルアクセスを共有すること、クライアントごとのプロバイダー設定変更を減らすこと、非公開の複数モデルサービスを運用することを用途として説明している。投稿者はMuseからNew APIなどを経由して各社モデルを利用する構成を提案しているが、Museとの互換性は提示資料では確認できない。

## 依存関係

- 公式READMEのローカルDocker手順はSQLiteを使う単一インスタンス構成。READMEには他の導入構成も記載されているが、ここでは提示された範囲で確認できる条件のみ記載。

## 実行条件

- 公式READMEのクイックスタートではDockerでコンテナを起動し、ポート3000をlocalhostに公開してSQLiteを利用する。初回にセットアップウィザードで管理者アカウントを作成し、上流APIキー、利用可能モデル、グループ割当を設定する。READMEは現行ソースツリーの説明であり、導入する版についてはリリースノートの確認を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDocker例に従い、データ用ディレクトリを作成して `calciumion/new-api:latest` コンテナを起動する。localhostのポート3000でセットアップを行い、管理者アカウントを作成。その後、上流APIキー・利用モデル・グループを設定してチャネルテストを実行し、モデル料金とユーザーの利用枠を設定してAPIキーを作成する。Muse側の設定手順は提示された一次資料にない。

## 変更履歴

- 2026-12-24: 初回登録
