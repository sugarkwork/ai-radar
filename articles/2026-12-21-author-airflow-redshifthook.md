---
name: "Airflow RedshiftHook のスナップショット取得時の例外"
genre: "article"
url: "https://github.com/apache/airflow/issues/79466"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/samtagon38824/status/2135234385930760608"]
fetched_at: "2026-12-23T07:58:26.849383+00:00"
---

# Airflow RedshiftHook のスナップショット取得時の例外

## テーマ

- Apache Airflow の Amazon プロバイダーにおける RedshiftHook.get_cluster_snapshot_status() の例外再現。

## 著者の主張

- 報告者によると、Snapshots が空の場合は IndexError、キーが欠落した場合は TypeError が発生する。unittest.mock で接続を差し替え、両方のレスポンスを返して再現するコードが掲載されている。期待動作は両方とも None を返すこと。

## 裏取り・注意点

- 公式リポジトリの Issue に再現コード、main での発生結果、期待動作が記載されている。unverified。実用・再現性は未確認。修正内容や修正版の提供は当該ページでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Apache Airflow GitHub Issue #79466。報告者 SachinyadavAug20、2026-12-21 公開。

## 変更履歴

- 2026-12-23: 初回登録
