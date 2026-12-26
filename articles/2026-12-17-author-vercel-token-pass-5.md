---
name: "Vercel Token Pass：料金・モデル別利用枠・5時間上限と支出制御"
genre: "article"
url: "https://vercel.com/docs/ai-gateway/token-pass"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "投稿本文では「scoped key」とあるが、公式ドキュメントではToken Pass-scoped keyの利用には作成時の設定が必要で、標準キーは上限後にAI Gatewayクレジットへフォールバックすると説明されている。投稿者が実際にどの設定を使ったかは未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/limkneo/status/2136444982387261521"]
fetched_at: "2026-12-26T02:03:24.164799+00:00"
---

# Vercel Token Pass：料金・モデル別利用枠・5時間上限と支出制御

## テーマ

- Vercel Token Passの料金、GLM 5.4での利用相当額、5時間ごとの利用上限、および上限到達時の支出制御。

## 著者の主張

- 投稿者は、月額$5のToken PassでGLM 5.4をlist price換算で最大$75分使え、5時間ごとの上限は月間枠の20%だと述べる。また、Token Passに限定したキーを使えば上限到達時に429となり、通常のAI Gateway利用料金へのフォールバックを避けられると説明している。

## 裏取り・注意点

- Vercel公式ドキュメントは、Token Passをチーム月額$5、GLM 5.4のlist-price利用相当を最大$75、固定5時間枠を月間allowanceの20%と記載している。Token Pass-scoped keyは5時間枠上限で429、月間allowance消尽で403となる。標準APIキーやOIDC認証では、枠上限またはプロバイダーエラー時に通常のAI Gatewayクレジットへフォールバックし得る。投稿者の実際のキー設定・利用結果は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式ドキュメント「Vercel Token Pass」：https://vercel.com/docs/ai-gateway/token-pass （料金・モデル別利用額・5時間上限・キーとフォールバックの説明。ページ表示の最終更新日は2026-12-17）

## 変更履歴

- 2026-12-26: 初回登録
