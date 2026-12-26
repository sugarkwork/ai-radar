---
name: "Krisp Voice Isolation APIの紹介とベンチマーク手順"
genre: "article"
url: "https://krisp.ai/blog/introducing-voice-isolation-api/"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "WERの数値と比較結果はKrispが実施・記載したベンチマークであり、独立した再現確認ではない。公式料金ページではStarterが$0.18/音声時間、Growthが月額$400で$0.12/音声時間と記載。新規アカウントの$30クレジットは12か月有効で、トップアップにはクレジットカードを添付すると記載されている。登録やAPI呼び出しは行っていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ZenithYeAI/status/2133047789823144212"]
fetched_at: "2026-12-26T05:34:21.758882+00:00"
---

# Krisp Voice Isolation APIの紹介とベンチマーク手順

## テーマ

- Krisp公式ブログによる、Voice Isolation APIの紹介と、音声認識の単語誤り率（WER）を用いたベンチマークの説明。APIはWebSocketで音声を送信し、背景の声やノイズを除去した音声を受け取るクラウドサービスとして説明されている。

## 著者の主張

- Krispは、Voice IsolationをVAD、turn detection、speech-to-textより前段に置き、主要話者の音声を残す用途を説明している。記事記載の同社ベンチマークでは、自社の265録音で平均WERが未処理音声の23.12%から5.82%になり、比較対象で次点のモデルは10.00%。ただし、これはKrispが実施した評価の報告である。公式記事には、背景音声がほとんどない電話音声では未処理音声のWERが最良だったシナリオも記載されている。

## 裏取り・注意点

- 公式API文書では、接続先はwss://streaming.krisp.ai/voice-isolation、認証にはAPIキーから生成した短期session tokenを使う。音声は16-bit mono PCMで、8 kHzまたは16 kHzに対応し、quickstartでは30 ms単位で送る。公式料金ページのStarterは月額料金なしで$0.18/音声時間、Growthは月額$400で$0.12/音声時間。新規アカウントには$30の無料クレジットがあり有効期間は12か月と記載されている。アカウント登録が必要で、トップアップにはカード添付が必要との記載もある。APIが音声を処理する言語の個別一覧は確認できず、記事は「音声認識エンジンごとの言語設定は不要」と説明している。実際の処理品質や利用条件の個別適合性はここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Krisp公式ブログ](https://krisp.ai/blog/introducing-voice-isolation-api/)、[Voice Isolation API仕様](https://developers-docs.krisp.ai/docs/realtime-voice-isolation)、[認証仕様](https://developers-docs.krisp.ai/docs/authentication)、[公式料金ページ](https://krisp.ai/pricing/)

## 変更履歴

- 2026-12-26: 初回登録
