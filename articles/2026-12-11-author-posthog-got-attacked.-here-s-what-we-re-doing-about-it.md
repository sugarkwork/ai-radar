---
name: "PostHog got attacked. Here's what we're doing about it"
genre: "article"
url: "https://posthog.com/blog/posthog-attack-dec-2026"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "攻撃経緯・影響・対策はPostHog Security Teamによる自己報告で、独立した第三者検証は確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rnrudnev/status/2131999192046297283"]
fetched_at: "2026-12-27T03:37:56.863916+00:00"
---

# PostHog got attacked. Here's what we're doing about it

## テーマ

- PostHogの内部システムへの侵入と、AIプロバイダーのAPIキーを含む情報へのアクセスについて、PostHog Security Teamが経緯と対応を説明する事後報告。

## 著者の主張

- PostHog Security Teamは、攻撃者がMCPサーバーの不具合、廃止予定の内部エンドポイントにあったSQLインジェクション、権限昇格につながる検証ロジックの不具合を順に利用したと報告している。平文データから第三者AIプロバイダーのキー329件を取得し、顧客321人の氏名とメールアドレスを閲覧したという。記事は、LLMトレースやAIチャット、SQLクエリに平文のキーが含まれ得ること、受信時のキーやパスワードの除去、内部通信の制限、最小権限化、ログ拡充などの対策を記載している。

## 裏取り・注意点

- 記事本文に攻撃のタイムライン、キーのプロバイダー別件数、影響範囲、対策が記載されている。これらはPostHog Security Teamの報告内容であり、独立した第三者による検証結果として扱わない。読者向けの対処として、記事は個人APIキーや不要な接続の確認、プロンプト・イベント・トレースに秘密情報を入れないこと、平文で送った秘密情報の交換を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [PostHog Security Teamによる事後報告](https://posthog.com/blog/posthog-attack-dec-2026)

## 変更履歴

- 2026-12-27: 初回登録
