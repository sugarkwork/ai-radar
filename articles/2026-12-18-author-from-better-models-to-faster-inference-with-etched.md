---
name: "From better models to faster inference with Etched"
genre: "article"
url: "https://openai.com/index/faster-inference-with-etched/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。性能値はOpenAIによる報告。具体的な実装コードや再現手順の詳細は記事に示されておらず、実用・再現性は未確認。"
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/tetumemo/status/2134661356326641821"]
fetched_at: "2026-12-20T22:15:40.255116+00:00"
---

# From better models to faster inference with Etched

## テーマ

- 未知のチップ向けに推論カーネルを作成し、測定結果を利用して最適化する事例。

## 著者の主張

- OpenAIによると、Etchedのプログラミングモデルとアーキテクチャの資料を基にKimi-K3のGated MLAカーネルを作成し、28時間で推定ルーフラインの97%に到達した。コサイン類似度は0.999超。既存の最適化済みKimi-K3では30時間でチップあたりのprefillスループットが約14.2%向上。DeepSeek-V3.1のdecodeは同時実行数1、16、256でそれぞれ27%、49%、116%改善した。Kimi KDA decodeは同時実行数8で専門家の基準から21.25%改善したという。

## 裏取り・注意点

- 公式記事は測定結果を次の変更に反映する手法を説明している。ルーフラインは計算能力とメモリ帯域から推定する上限。学習データにEtchedの環境が含まれないという説明と性能値は著者の報告。DeepSeekのKLダイバージェンスは各条件で0.015以下と報告されている。独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI、2026年12月18日。https://openai.com/index/faster-inference-with-etched/

## 変更履歴

- 2026-12-20: 初回登録
