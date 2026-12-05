---
name: "Centurion"
genre: "other"
url: "https://github.com/RobertoDure/centurion"
repo: "RobertoDure/centurion"
license: "unknown"
stars: 1
language: "TypeScript"
created: "2026-10-02"
updated: "2026-11-25"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 27
size_kb: 622
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンス表示がなく、API計測値もlicense=unknown。Jevの評価品質や実環境での効果は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/GitTrend0x/status/2125220584623640879"]
fetched_at: "2026-11-25T17:27:26.151785+00:00"
---

# Centurion

> 出典の確認日時: 2026-11-25 17:26 UTC ～ 2026-11-25 17:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、各システムからKafkaへ送ったログを順に読み取り、ルールの評価をJevに依頼します。一致したログにフラグを付け、アクションを実行する構成です。Reactダッシュボードでルールを管理し、処理状況をライブ表示します。配信はat-least-onceで、DBトランザクション後にオフセットを確定し、フラグとアクション実行には重複防止キーを使うと説明されています。

## 目的・背景

- ログの取り込み、ルール評価、該当ログへのアクションをまとめて扱う構成です。READMEはKafkaコンシューマー、Jevゲートウェイ、ルールエンジン、Postgres上のフラグとアクションoutbox、およびREST/SSEダッシュボードの役割を示しています。

## 依存関係

- README記載の前提はNode.js 20以上、pnpm、Kafka・Postgres・jev-mock用のDockerです。ライブJevを使う場合はTYPESAFE_API_KEYが必要で、ローカル開発はjev-mockを使えます。

## 実行条件

- READMEのローカル手順は、pnpm install、pnpm infra:up、.env.exampleから.envを作成、pnpm db:migrateの順です。その後、APIとダッシュボードをそれぞれdev起動します。ライブJev利用時はTYPESAFE_API_KEYが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pnpm install` → `pnpm infra:up` → `cp .env.example .env` → `pnpm db:migrate` → `pnpm --filter @centurion/api dev` と `pnpm --filter @centurion/dashboard dev`。ログ送信例では`@centurion/client-lib`の`LogClient`に`localhost:9092`と`logs.raw`を設定し、`send`でログを送り、最後に`close`します。

## 変更履歴

- 2026-12-05: 初回登録
