---
name: "AwsAuthManagerのSAMLログイン後に要求ページへ戻れない問題と修正案"
genre: "article"
url: "https://github.com/apache/airflow/issues/77208"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "投稿者はパッチと95件の認証マネージャーテスト通過を報告していますが、これは投稿者の申告であり、独立した実測ではありません。issue上ではPRがまだ作成されていないと表示されています。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/samtagon38824/status/2123254288969544011"]
fetched_at: "2026-12-24T13:56:33.605271+00:00"
---

# AwsAuthManagerのSAMLログイン後に要求ページへ戻れない問題と修正案

## テーマ

- Apache AirflowのAwsAuthManagerでSAMLログインを行うと、ログイン前に開いていたDAGやタスク実行などのページへの遷移先（next_url）が保持されず、ログイン後にホームへ戻る問題。

## 著者の主張

- 投稿者は、ログインURLにnextを付け、ログインルートでis_safe_url()による検証後に短期のHTTP-only Cookieへ保存し、SAMLコールバックで安全性を再確認して遷移先へリダイレクトする案を提示しています。保存先がない、または安全でない場合はapi.base_urlへ戻し、Cookieを削除する設計です。投稿者はパッチと認証マネージャーのユニットテスト95件の通過も報告しています。

## 裏取り・注意点

- GitHub issue本文には問題の説明と再現手順があり、コメントには具体的な修正案があります。パッチおよびテスト結果は投稿者の報告で、独立確認されていません。issueの表示では関連PRはまだありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Apache Airflow GitHub issue #77208。

## 変更履歴

- 2026-12-24: 初回登録
