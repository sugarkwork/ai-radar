---
name: "AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation"
genre: "article"
url: "https://arxiv.org/abs/2612.36316"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2135759839284601176"]
fetched_at: "2026-12-24T04:28:50.204256+00:00"
---

# AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation

## テーマ

- 2-bit量子化したオンデバイスLLMの精度低下を、入力領域ごとの低ランク補償と補償データの先読みで抑えるAquaPICを扱う研究論文。

## 著者の主張

- 著者らは、入力領域ごとに特化した補償行列を二次メモリに保存し、前のブロックの計算中に次の補償行列を選択・先読みする手法を提案している。論文の要旨では、2つのLLMと2つの量子化手法で、同ランクの最良ベースラインに対しゼロショット精度が平均6.8ポイント向上し、離散GPUおよび統合メモリ構成でレイテンシ増加が平均2.26%と報告されている。これらは著者の実験報告であり、独立に再現・検証された値ではない。

## 裏取り・注意点

- arXiv掲載の論文要旨で手法と評価値を確認した。論文の提出日は2026-12-22。要旨だけでは、個別モデル・量子化方式ごとの結果や実験条件の詳細までは判断できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.36316

## 変更履歴

- 2026-12-24: 初回登録
