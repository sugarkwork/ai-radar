---
name: "Terminal-RSI: Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine"
genre: "article"
url: "https://arxiv.org/abs/2610.22192"
published: "2026-10-15"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2119656988195844436"]
fetched_at: "2026-12-04T10:34:08.883741+00:00"
---

# Terminal-RSI: Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine

## テーマ

- ターミナル操作エージェントの部分的な進捗を完了へ近づけるため、検証済み軌跡の再書き換え（Recursive Self-Rewrite, RSR）とcriticを引き継ぐ再帰的な方策改善（Recursive Policy-Refine, RPR）を組み合わせる手法を提案する論文。

## 著者の主張

- 著者らは、ターン境界を考慮したTB-GAE、タスク群ごとの進捗を調整するFamily Dense Reward、厳密な成功と部分点を分けるSuccess-Prioritized Rewardなどを導入したと説明している。Qwen3.8-27Bを基盤とする5段階の学習で得たTerminal-RSI-27Bについて、Terminal-Bench 4.0で19.84%、2.1で86.52%、3.0で16.95%、Hardで79.00%、LHTBの厳密完了数が0/46から5/46、SWR100成功率が3.00%から6.00%になったと報告している。これらは論文中の著者報告値。

## 裏取り・注意点

- arXivの掲載ページで論文タイトル、著者、公開日、要旨、版履歴を確認した。評価値は論文の要旨に記載された結果であり、ここでは独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2610.22192

## 変更履歴

- 2026-12-04: 初回登録
