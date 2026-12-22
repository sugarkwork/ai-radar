---
name: "You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers"
genre: "article"
url: "https://blog.cloudflare.com/oidc-workers-bindings/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事に記載された手順や機能の実用性・再現性は独立に確認していません。Cloudflareは両バインディングをopen betaと説明しています。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/masahirochaen/status/2135163923271987586"]
fetched_at: "2026-12-22T21:20:59.276645+00:00"
---

# You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers

## テーマ

- Cloudflare WorkersからAWS、Google Cloud、Anthropic、OpenAIなどへ、静的キーを使わずOIDC認証で接続するためのバインディングを紹介する技術記事。

## 著者の主張

- 著者らは、federated_credentialsバインディングではWorkerからscoped fetch()を呼び、OIDC署名やプロバイダー認証情報の交換をCloudflareランタイムが扱うため、トークンをWorkerコードに渡さずに外部サービスへ認証できると説明しています。また、oidc_tokensはgetToken()で署名済みJWTを返す別バインディングとして説明されています。これらは記事中の著者による機能・効果の説明です。

## 裏取り・注意点

- 記事にはAWS向けの設定例として、cloudflare.config.tsでfederated_credentialsを宣言し、AWS IAMにOIDCプロバイダーを登録してロールのtrust policyでWorkerのsubjectを制限し、Workerからbinding.fetch()を呼ぶ手順が掲載されています。Cloudflareは対応プロバイダーやセキュリティ上の挙動を記事内で説明していますが、ここでは実環境での動作を独立検証していません。記事は両バインディングをopen betaとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare Blog, “You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers”

## 変更履歴

- 2026-12-22: 初回登録
