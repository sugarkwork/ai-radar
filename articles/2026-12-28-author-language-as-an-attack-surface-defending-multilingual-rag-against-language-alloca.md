---
name: "Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning"
genre: "article"
url: "https://arxiv.org/abs/2612.44789"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "未査読のプレプリント。実験結果と防御効果は著者らの報告であり、独立実測として確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138335118498361528"]
fetched_at: "2026-12-30T21:03:46.120073+00:00"
---

# Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation Poisoning

## テーマ

- 多言語RAGで、クエリと同じ言語の文章を優先しやすい再ランキングが、誤情報の証拠選択や回答への影響をどう変えるかを調べる研究。

## 著者の主張

- 著者らは、同じ誤情報を複数言語へ異なる配分で配置し、誤情報予算とクリーンな候補集合を固定する実験手順を提示している。6つの多言語再ランキングモデルで、誤情報をクエリ言語に集中させた場合に攻撃成功率が最大27.5ポイント上昇したと報告。証拠選択時点で誤情報がTop-kに入りやすくなるとの分析に基づき、クエリごとのクリーンなTop-k基準より多言語の誤情報を下位に順位付けするRAMPARTを提案し、MKQAおよびXOR-TyDiでの評価結果を報告している。これらの数値と効果は論文著者の実験報告。

## 裏取り・注意点

- arXiv掲載のv1プレプリント。独立した再現実験や実運用での効果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.44789

## 変更履歴

- 2026-12-30: 初回登録
