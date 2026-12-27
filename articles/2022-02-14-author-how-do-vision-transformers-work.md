---
name: "How Do Vision Transformers Work?"
genre: "article"
url: "https://arxiv.org/abs/2202.06709"
published: "2022-02-14"
flags: ["unverified"]
risk_notes: "「低域通過／高域通過」や損失景観に関する記述は論文著者の分析・主張として掲載。今回の確認は論文の要旨と書誌情報に基づき、独立した再現実験や結果の検証は行っていない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peony__snow/status/2137030927486448087"]
fetched_at: "2026-12-27T23:32:00.422301+00:00"
---

# How Do Vision Transformers Work?

## テーマ

- 視覚タスクにおけるmulti-head self-attention（MSA）とVision Transformer（ViT）の働きを分析する。

## 著者の主張

- 著者らは、MSAが損失景観を平坦化して精度だけでなく汎化にも寄与すると述べる。また、MSAは低域通過フィルター、畳み込み（Conv）は高域通過フィルターとして振る舞い、両者は相補的だと説明する。さらに、段階型ニューラルネットワークを小規模な個別モデルの直列接続として捉え、各段階の末尾のConvをMSAに置き換えるAlterNetを提案している。

## 裏取り・注意点

- arXivの一次ページでは、論文が2022年2月14日に投稿され、ICLR 2022 Spotlightと記載されていること、および要旨に記された分析・提案を確認した。これらの効果は著者らの論文上の報告であり、この登録では独立実測として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ: https://arxiv.org/abs/2202.06709

## 変更履歴

- 2026-12-27: 初回登録
