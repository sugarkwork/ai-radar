---
name: "Cloudflare AI Gatewayのマルチプロバイダールーティング"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-12-02-multi-provider-routing/"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "cf-aig-allowed-providersによる単一リクエストの指定は、公式記事ではマルチプロバイダールーティングが無効の場合の説明。cf-aig-provider-orderは優先指定であり、優先先が不健全な場合などに別プロバイダーが選ばれる可能性があるため、投稿の「固定」表現は条件付き。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryan11233883/status/2130589741301346763"]
fetched_at: "2026-12-28T17:48:36.841982+00:00"
---

# Cloudflare AI Gatewayのマルチプロバイダールーティング

## テーマ

- Cloudflare AI Gatewayのマルチプロバイダールーティングと、リクエストで利用するプロバイダーの指定・優先順設定。

## 著者の主張

- Cloudflareは、マルチプロバイダールーティングが有効な場合、同じモデルを提供する複数プロバイダーへリクエストを送れると説明している。例としてClaudeモデルをAnthropicまたはGoogle Vertex AIで処理できる。2026年12月9日以降に新規作成するゲートウェイでは同機能が既定で有効になる。

## 裏取り・注意点

- 公式記事には、機能の有効化手順、無効時にcf-aig-allowed-providersヘッダーで単一リクエストのプロバイダーを指定する方法、およびcf-aig-provider-orderヘッダーで優先順を指定する例がある。provider-orderは優先設定であり、プロバイダー集合を制限せず、優先先が不健全な場合は別のプロバイダーが選ばれ得る。投稿の「固定」は、記事が説明する条件を添えて解釈する必要がある。記載された手順は公式資料上で確認したもので、こちらで実行・独立検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式チェンジログ「Route requests to any provider that offers a model with multi-provider routing」。公開日と機能説明、ヘッダー名および設定例を確認。

## 変更履歴

- 2026-12-28: 初回登録
