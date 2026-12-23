---
name: "PostHog’s Breach: Public Code"
genre: "article"
url: "https://sesamedisk.com/posthogs-breach-public-code/"
published: "2026-12-12"
author: "Dagny Taggart"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/abel_aguzmans/status/2133893904999362567"]
fetched_at: "2026-12-23T11:41:43.993712+00:00"
---

# PostHog’s Breach: Public Code

## テーマ

- PostHogの2026年12月の侵入事例を基に、MCPサーバーの内部通信制限、認証情報の権限、ログ記録、AIプロバイダーのキー管理を点検する記事。実用・再現性は未確認。

## 著者の主張

- 著者は、MCPサーバーが接続できる宛先を制限し、保存するトレースなどから平文キーを除去することを重視する。内部通信の許可先、サービスごとの認証情報の権限、呼び出し内容のログ、キーの保管場所を確認するよう提案している。

## 裏取り・注意点

- PostHog公式報告は、MCPの不具合、旧エンドポイントのSQLインジェクション、権限検証の不具合と、平文のAIプロバイダーキー329件へのアクセスを記載している。PSA-2026-00003はCritical、Fixed。暗号化された設定内のキーは露出の可能性として扱われ、329件とは区別される。著者の「公開コードが攻撃者の作業を短縮した」という評価や、特定の保管方法だけで侵害を防げるという含意は独立に確認できない。点検項目の実機での実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://sesamedisk.com/posthogs-breach-public-code/ — 著者と公開日、点検項目を確認。公式事故報告 https://posthog.com/blog/posthog-attack-dec-2026 — 経緯、露出件数、対策、利用者向け対応。公式アドバイザリ https://posthog.com/handbook/company/security-advisories — 重大度と修正状況。

## 変更履歴

- 2026-12-23: 初回登録
