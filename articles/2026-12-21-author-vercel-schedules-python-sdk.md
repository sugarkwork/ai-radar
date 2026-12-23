---
name: "Vercel Schedules Python SDKの公開ベータと静的・動的スケジュールの設定例"
genre: "article"
url: "https://vercel.com/changelog/vercel-schedules-sdk-is-now-available-in-python"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135322307245527222"]
fetched_at: "2026-12-23T01:39:12.984752+00:00"
---

# Vercel Schedules Python SDKの公開ベータと静的・動的スケジュールの設定例

## テーマ

- Vercel Schedules Python SDKを使い、Python関数に静的な定期実行を設定する方法と、実行時に動的スケジュールを作成する例を紹介するVercel公式変更履歴。

## 著者の主張

- VercelはPython SDKが公開ベータになったと告知している。記事の例では、`@schedule(cron=Cron(hour=3))` を関数に付け、`vercel.json` の `schedules.jobs` に `root`、`runtime: "python"`、`entrypoint` を設定して静的スケジュールを登録する。動的スケジュールの例では `create_schedule` にcron、タイムゾーン、Queuesのtopic、payloadを渡し、記事は顧客ごとのタイムゾーン設定や再デプロイなしの管理を用途として説明している。これらは記事と公式SDK資料の記載であり、独立した実機検証結果ではない。

## 裏取り・注意点

- 公式Python SDKリファレンスにも静的スケジュールのデコレーターと動的スケジュール作成の手順が掲載されている。リファレンスではPython 3.11以降が必要とされ、動的スケジュールはQueues topicを対象とする。記事は公開ベータとして案内しており、実用性や個別環境での再現性は確認していない。記事中の15分 `max_duration` の例にはProまたはEnterpriseの拡張実行時間が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式変更履歴（公開日2026-12-21）: https://vercel.com/changelog/vercel-schedules-sdk-is-now-available-in-python

Vercel公式Python SDKリファレンス: https://examples.vercel.com/docs/schedules/sdk/python

## 変更履歴

- 2026-12-23: 初回登録
