---
name: "Do not Abstain! Identify and Solve the Uncertainty"
genre: "article"
url: "https://arxiv.org/abs/2506.00780"
published: "2025-06-01"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136365405757231149"]
fetched_at: "2026-12-25T08:07:53.703555+00:00"
---

# Do not Abstain! Identify and Solve the Uncertainty

## テーマ

- LLMの不確実性を資料不足・能力不足・質問の曖昧さに分けて評価するConfuseBenchと、追加質問を利用して原因を診断する手法を紹介する研究。

## 著者の主張

- 著者らは、評価したモデルが能力不足を質問の曖昧さと取り違えやすいと報告する。文脈に応じた追加質問を生成し、その回答の一意性などから原因を判断する方法を提案する。資料不足には検索、能力不足には推論の追加、曖昧さにはユーザーへの確認を対応させる。追加質問の生成を改善する学習法としてInteractDPOも提案している。

## 裏取り・注意点

- 原文の第3〜6節でベンチマーク構築、診断方法、実験を確認。著者らは三分類をさらに細分化できることを限界として挙げる。ツール利用の評価では実際の実行結果の代わりにツール呼び出し列を用いる。実運用全般での改善を示す結果としては扱えない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Liuほか、arXiv:2506.00780。初回投稿は2025-06-01。ACL 2025の論文掲載ページも確認。https://arxiv.org/html/2506.00780v2 https://aclanthology.org/2025.acl-long.840/

## 変更履歴

- 2026-12-25: 初回登録
