---
name: "FedACT: Federated Adaptive Coordinate Trust Modulation for Robust Transformer Training under Data Heterogeneity"
genre: "article"
url: "https://arxiv.org/abs/2607.03763"
published: "2026-07-04"
flags: ["unverified"]
risk_notes: "unverified。実験結果は著者の報告であり、独立した再現確認はしていない。コードは「will be released」と記載されており、確認時点で配布先は示されていない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138475874856873999"]
fetched_at: "2026-12-31T04:15:36.917321+00:00"
---

# FedACT: Federated Adaptive Coordinate Trust Modulation for Robust Transformer Training under Data Heterogeneity

## テーマ

- 異質なデータを持つクライアント間での連合Transformer学習において、クライアント更新を全座標へ一様に適用する際の座標ごとの信頼度の違いを扱うFedACTを提案する論文。

## 著者の主張

- 著者らは、グローバルに補正した適応方向を作り、ローカル勾配とグローバル補正の両方に支持される座標に大きな更新を割り当て、その他の座標にも小さな非ゼロ更新を残すと説明している。論文ページは、連合ビジョンTransformer、CNN、LLMの事前学習・ファインチューニングで強い連合適応最適化ベースラインを上回り、特にデータ異質性が強いTransformerで大きな改善があったと著者が報告している。これらは論文上の著者報告であり、独立実測ではない。

## 裏取り・注意点

- arXivの一次ページで題名、要旨、著者、投稿日、改訂日、AAAI 2027採択との記載を確認。コードは公開予定と記載されているが、ページに配布先は示されていない。結果の独立再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2607.03763)

## 変更履歴

- 2026-12-31: 初回登録
