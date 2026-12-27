---
name: "JobSync"
genre: "other"
url: "https://github.com/Gsync/jobsync"
repo: "Gsync/jobsync"
license: "MIT"
stars: 1621
language: "TypeScript"
created: "2024-05-21"
updated: "2026-12-22"
forks: 298
open_issues: 41
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20362
archived: false
flags: ["unverified"]
risk_notes: "初回起動時は、未完了のセットアップに到達できる人が既定で管理者アカウントを作成できます。READMEは、信頼できるネットワークで起動するか、他者が到達できる環境では初回起動前にREQUIRE_SETUP_SECRET=trueを設定するよう案内しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131819120593149972"]
fetched_at: "2026-12-27T07:44:34.643519+00:00"
---

# JobSync

## 出来ること

- 応募先と進捗、履歴書、連絡先、面接、タスクを管理する求職支援ツールです。READMEには、PDF・Word履歴書のAI取り込み、AIによる履歴書レビューと求人マッチング、カバーレター作成、企業の求人ページを対象にした自動求人探索が記載されています。ブラウザー拡張機能やMCP連携も案内されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- READMEは、応募情報や面接、履歴書などが表計算・メモ・ブラウザータブに分散する問題を、一元管理する目的を説明しています。セルフホストにより履歴書や応募データを自分のサーバーに置くこと、OllamaやOpenAI互換サーバーなどをAI接続先にできることも説明されています。

## 依存関係

- Quick StartではDockerのインストールと起動を前提とし、既定構成では同梱のPostgresを使用します。AI機能を使う場合のプロバイダー設定はサインイン後のSettingsで行うとREADMEにあります。README記載の範囲を超える依存関係は確認していません。

## 実行条件

- README記載の最短導入は、リポジトリをcloneして`docker compose up`を実行する方法です。初回起動時にアプリイメージを取得します。管理者セットアップ前はネットワーク到達性に注意が必要で、他者がアクセスできる場合は初回起動前に`.env`で`REQUIRE_SETUP_SECRET=true`を設定するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerを起動し、次を実行します。

```sh
git clone https://github.com/Gsync/jobsync.git
cd jobsync
docker compose up
```

初回起動後にブラウザーでアプリを開き、管理者アカウントを作成します。AIプロバイダーのAPIキーは、サインイン後にSettingsで設定します。

## 変更履歴

- 2026-12-27: 初回登録
