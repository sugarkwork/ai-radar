---
name: "Gemini Decision 2: From Early Access Testing to Production on CodingCat.dev"
genre: "article"
url: "https://dev.to/codingcatdev/gemini-decision-2-from-early-access-testing-to-production-on-codingcatdev-56od"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "記事掲載の手順は著者による説明であり、ここでは実行・再現していない。性能値、精度、料金、無料枠などの主張も著者の記載で、独立検証はしていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134162081314419025"]
fetched_at: "2026-12-22T11:34:43.434520+00:00"
---

# Gemini Decision 2: From Early Access Testing to Production on CodingCat.dev

## テーマ

- Gemini Decision 2 を CodingCat.dev の検索ルーティングへ組み込む方法と、旧モデルからの移行時の注意点を扱う記事。

## 著者の主張

- 著者は、Early Access 版から GA 版への切り替えはモデル ID の交換で済み、Python SDK または Cloudflare Worker の fetch で Decisions API を呼び出せると説明している。著者の本番環境で行った Clairic との比較では、5件の検索に対する Decision 2 の応答時間を131〜342msと報告し、特定クエリではルーティング結果も改善したとしている。また、confidence の再校正に伴い既存のしきい値を再検証するよう勧めている。これらは記事著者の報告である。

## 裏取り・注意点

- 記事には Python SDK（google-genai v3.2+）で v1beta を指定し、typed question（noul、choice）を渡す例と、Cloudflare Worker から /v1beta/decisions へ POST する fetch の例が掲載されている。手順の出典は記事そのもの。実用性や再現性は未確認であり、ベンチマーク値やモデルの効果も独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://dev.to/codingcatdev/gemini-decision-2-from-early-access-testing-to-production-on-codingcatdev-56od)（Alex Patterson for CodingCatDev、2026-12-17公開）。記事は [CodingCat.dev の元記事](https://codingcat.dev/post/gemini-decision-2-eap-to-ga-codingcat-dev) へのリンクも掲載している。

## 変更履歴

- 2026-12-22: 初回登録
