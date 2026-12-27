---
name: "Does what works on cloud GPUs work on my MacBook? (Part 2)"
genre: "eval"
url: "https://x.com/say_lee_x/status/2131431275789787277"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/say_lee_x/status/2131431275789787277"]
fetched_at: "2026-12-27T15:41:39.672683+00:00"
---

# Does what works on cloud GPUs work on my MacBook? (Part 2)

## テーマ

- Apple Siliconのローカル推論で、MHA・GQA・MQA・MLAの速度やメモリ使用量がどう変わるかを、実モデルとの照合、KVキャッシュ量子化、MLA変換後の品質評価を通じて調べた記事。

## 著者の主張

- 著者は、ベースM1 MacBook（16 GB）でllama.cpp Metalを使い、実モデルを含む測定を行ったと報告している。記事中の測定では、q4_0キャッシュは32KコンテキストでMHAを速くした一方、GQA・MQA・MLA absorbedでは遅くなった。著者は、キャッシュ量子化の速度効果は注意処理がメモリ帯域律速か計算律速かに左右されると説明している。別の品質評価では、SmolLM-135MのMHA2MLA変換・微調整版について、KVキャッシュが81%小さくなりWikiText-2 perplexityが17.5から22.5に上がったと報告。これらは記事著者による実験結果と解釈である。

## 裏取り・注意点

- 記事本文には環境、比較条件、数値表、限界が記載され、著者はQwen3-4Bの32Kで実モデルが合成モデルより6%遅かった原因は未解明としている。また速度測定のMHA・MQA・MLAは主に合成モデルで、実モデルとの照合はGQAで行ったと明記。品質評価は小規模モデルとWikiText-2に限られ、perplexityは実タスクでの回答品質と同じ指標ではない。数値の独立再測定や実機での追試は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Saylee本人の記事。公開日: 2026-12-16。記事内に測定条件、表、限界、raw dataへのGitHubリンクがある。

## 変更履歴

- 2026-12-27: 初回登録
