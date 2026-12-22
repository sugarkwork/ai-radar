---
name: "Crawl your own site faster with /crawl"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-12-18-crawl-owned-zones/"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2134686716741226739"]
fetched_at: "2026-12-21T07:35:38.112327+00:00"
---

# Crawl your own site faster with /crawl

## テーマ

- Cloudflare Browser Runで、自分のアカウントが所有するゾーンのサイトをクロールする設定。RAG用の文書収集や知識ベース更新に利用できる。公式文書では、Browser Run - Edit権限のAPIトークンを用い、POST /client/v4/accounts/{account_id}/browser-run/crawl に {"url":"https://www.example.com/","ownedZoneCrawl":true,"limit":500} を送る。返されたジョブIDで結果を取得する。

## 著者の主張

- Cloudflareによると、ownedZoneCrawlを有効にするとcrawl-delayを無視し、最大10ページを並列取得する。源サイトの応答に応じて並列数を調整し、5xxやタイムアウト時には減速、429時にはRetry-Afterに従って一時停止する。Allow・DisallowとContent Signalsは引き続き適用される。

## 裏取り・注意点

- 公式API文書で既定値false、開始URLが同一アカウントの有効なゾーンに属する必要があることを確認。条件を満たさない場合は400。所有確認ができない場合は503となる。公式手順では並列数は2から増加し、429による停止は最大1時間。別アカウントのサイトは通常速度となる。最大10並列は10倍の速度を保証しない。WAFは引き続き適用され、従来のUser-Agent完全一致ルールはowned-zone形式に一致しない場合がある。公式文書は製品トークンの部分一致またはbot detection ID 128292352による照合を案内している。実機での速度やWAF設定の効果は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare Changelog（2026-12-18）、Browser Run /crawl公式手順、Cloudflare APIのcreate仕様。

## 変更履歴

- 2026-12-22: 初回登録
