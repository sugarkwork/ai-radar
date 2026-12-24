---
name: "Benchmarking Tool-Grounded Intent Classification of Multimodal Agents with Everyday Requests and Twin Tools"
genre: "eval"
url: "https://arxiv.org/abs/2612.39366"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "ベンチマークのデータ・コード・実行結果は論文ページで今後公開予定とされており、今回その配布物や独立再現は確認していない。17モデルでの傾向は論文著者の報告で、独立実測ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136159785007398940"]
fetched_at: "2026-12-24T18:30:29.387319+00:00"
---

# Benchmarking Tool-Grounded Intent Classification of Multimodal Agents with Everyday Requests and Twin Tools

## テーマ

- 長いツール一覧から、日常的なマルチモーダル依頼に合うツールを選ぶ、確認を求める、対応不可とする、または直接回答するエージェントの意図分類を評価する研究。

## 著者の主張

- 著者らはTwIntent-Benchを提案。論文によると、2,226件のマルチモーダル依頼を収録し、ツール一覧は平均66.2件。依頼ごとに操作の明示度が異なる3種類の言い回しを用意し、正しいツールと似た性質の「twin tool」を含む選択肢や、正解ツールを欠きtwinを残す選択肢を設ける。シミュレーション環境で最初の判断とタスク成功の両方を採点し、17モデルでは日常的な言い回しの誤判断や、利用可能なツールが合わない場面でtwinを選ぶ傾向が見られたと報告している。

## 裏取り・注意点

- arXivの論文ページで題名、著者、2026-12-23の投稿日、要旨を確認。ベンチマークの構成と評価方法は論文本文に記載されている。モデル比較の結果は著者らの実験報告であり、独立検証ではない。データ・コード・実行結果は公開予定と記載されているが、今回配布物の公開や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.39366

## 変更履歴

- 2026-12-24: 初回登録
