---
name: "From 24 hours to 6 seconds: Support agents with ADK and Cloud SQL"
genre: "rag"
url: "https://cloud.google.com/blog/topics/developers-practitioners/from-24-hours-to-6-seconds-support-agents-with-adk-and-cloud-sql"
published: "2026-12-17"
author: "Bobby Power"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/shubh6200/status/2133974907822416230"]
fetched_at: "2026-12-23T09:27:45.988523+00:00"
---

# From 24 hours to 6 seconds: Support agents with ADK and Cloud SQL

## テーマ

- Markdownの更新をCloud Runで検証し、見出し構造に沿って分割する。Cloud SQL for PostgreSQLで埋め込みを生成・保存し、pgvectorで検索する。ADKの型付きツールで検索を実行し、Pub/SubとBigQueryで評価用ログを非同期処理する。

## 著者の主張

- 著者は、従来最大24時間かかる知識更新を6秒未満に短縮する参照構成を紹介している。埋め込み生成とベクトル保存をDB内で行い、定期クロールを省く設計を説明している。

## 裏取り・注意点

- 記事の遅延表は設計上の推定値で、典型的な1～2 KBのMarkdownとウォーム状態のインスタンスを前提とする。6秒未満を独立実測した結果としては扱えない。投稿ではPub/Subが取り込みを起動するとされるが、公式記事では取り込みは認証付きHTTPSとSQLの同期経路、Pub/Subは非同期テレメトリに使用される。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Cloud Blogの原記事と公式デプロイ手順を参照。

## 変更履歴

- 2026-12-23: 初回登録
