---
name: "Apache Airflow AwsAuthManager の一括認可で entity_id=None のとき entityId が欠落する問題"
genre: "article"
url: "https://github.com/apache/airflow/issues/78961"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "不具合の再現・影響範囲および修正案の有効性は独立検証していない。issue本文では修正PRの提出希望が述べられているが、このページ上ではPRや修正の完了を確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/samtagon38824/status/2132904753516712131"]
fetched_at: "2026-12-26T07:43:45.810242+00:00"
---

# Apache Airflow AwsAuthManager の一括認可で entity_id=None のとき entityId が欠落する問題

## テーマ

- Apache Airflow の AwsAuthManager における一括認可リクエストで、resource ID が None の場合に resource.entityId がペイロードから欠落すると報告されたissue。対象プロバイダーは amazon、対象バージョン欄は main。

## 著者の主張

- issue投稿者によると、batch_is_authorized_dag、batch_is_authorized_connection、batch_is_authorized_pool、batch_is_authorized_variable のリクエストで details がない、または resource ID が空・None の場合、entity_id=None を含む IsAuthorizedRequest が組み立てられる。request.get("entity_id", "*") はキーが存在するため None を返し、その後 prune_dict() が entityId を除くという説明。投稿者は entity_id が None または空の場合に "*" へフォールバックし、is_authorized() と揃える案を示し、None を扱う単体テストを含むPRを提出したいと述べている。issue本文には再現用Pythonコードも掲載されている。

## 裏取り・注意点

- これは公式 apache/airflow リポジトリ上のissue本文に記載された投稿者の報告と再現例であり、独立した再現や修正確認の結果ではない。issueページには関連PRやブランチが表示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- https://github.com/apache/airflow/issues/78961

## 変更履歴

- 2026-12-26: 初回登録
