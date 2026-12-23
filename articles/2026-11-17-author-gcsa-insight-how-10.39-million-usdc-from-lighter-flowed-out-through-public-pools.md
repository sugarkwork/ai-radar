---
name: "GCSA Insight: How 10.39 million USDC from Lighter flowed out through public pools"
genre: "article"
url: "https://media.gcsa.com/en-US/news-3731141"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "最終的な純損失額は記事時点で未確定。API鍵流出の原因と内部権限の説明はLighterの報告に基づく。内部処理は独立検証していない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122984193345147332"]
fetched_at: "2026-12-23T22:03:22.904093+00:00"
---

# GCSA Insight: How 10.39 million USDC from Lighter flowed out through public pools

## テーマ

- Lighterの資金流出事件を題材に、署名実装とAPI鍵の権限、内部振替とプール持分の償還を組み合わせた際の認可リスクを解説する記事。

## 著者の主張

- GCSAは、Lighterの報告に基づき、独自署名コードでのnonce再利用がAPI秘密鍵の露出につながったと説明する。公式SDKは影響を受けなかったとLighterは述べている。監査では個別の権限に加え、第三者の償還可能資産を変化させる操作の組み合わせも確認するよう提案している。

## 裏取り・注意点

- GCSAは公開チェーン上の単一流出を10,393,057 USDC、交換総額を約5,764 ETHと記載。Bitqueryの追跡記事でも流出額と交換総量を確認できた。Lighterが述べた対策は、プールへの送金時のウォレット署名要求とAPI署名データの公開calldataからの移動。対策の実装・有効性と内部処理は実用・再現性未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GCSA記事 https://media.gcsa.com/en-US/news-3731141
Bitqueryのオンチェーン調査 https://www.bitquery.io/investigations/lighter-hack
記事が参照するLighter公式報告 https://x.com/Lighter_xyz/status/2122394446343946717 （本文取得不可）

## 変更履歴

- 2026-12-23: 初回登録
