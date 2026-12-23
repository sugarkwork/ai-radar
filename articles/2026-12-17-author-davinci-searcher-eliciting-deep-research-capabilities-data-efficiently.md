---
name: "daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently"
genre: "article"
url: "https://arxiv.org/abs/2612.29038"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2133872409581142470"]
fetched_at: "2026-12-23T12:10:07.245294+00:00"
---

# daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently

## テーマ

- Wikidataを用いて複数エンティティにまたがる検索課題を生成し、調査軌跡の反復を指標に選別して教師あり微調整する手法。

## 著者の主張

- 著者の評価では、2,000件の軌跡で学習した35B-A3Bと4BのBrowseCompスコアはそれぞれ66.4%、57.8%。基盤モデルの34.6%、25.6%から向上した。各ターンの推論長の最大値を反復の代理指標として使い、最終回答の正誤を必須条件にしない選別も検討している。

## 裏取り・注意点

- 数値は論文の報告値。35Bの33.0%は15K件のS1-DRによる比較であり、Red-SearcherのSFT比較は10K件。評価は3回平均のpass@1で、BrowseComp系ではDiscard-allを使用し、各試行に150分の制限を設けている。実用・再現性は独立に未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Wangほか、arXiv:2612.29038v1。https://arxiv.org/abs/2612.29038 https://arxiv.org/html/2612.29038

## 変更履歴

- 2026-12-23: 初回登録
