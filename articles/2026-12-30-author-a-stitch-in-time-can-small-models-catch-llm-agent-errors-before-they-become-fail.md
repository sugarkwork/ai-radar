---
name: "A Stitch in Time: Can Small Models Catch LLM Agent Errors Before They Become Failures?"
genre: "article"
url: "https://arxiv.org/abs/2612.47830"
published: "2026-12-30"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2138898769978503624"]
fetched_at: "2027-01-02T02:26:46.212450+00:00"
---

# A Stitch in Time: Can Small Models Catch LLM Agent Errors Before They Become Failures?

## テーマ

- LLMエージェントの操作履歴と実行予定の行動から、失敗につながる誤操作を実行前に検出する小規模モデルSTITCHを扱う研究論文。

## 著者の主張

- 論文の要旨によると、STITCHは100万未満のパラメータを持つ因果Transformerで、12,000件・4領域・9種類の誤りを含む模擬エピソードからなるAgentSlipsを用いて検討された。著者らは、誤操作検出のAUROCが0.975、特徴モデルとの融合で0.982、アラームに応じて行動を修正する閉ループ実験でタスク成功率が64.1%から77.6%に上がったと報告している。これらは論文中の実験結果であり、独立した追試結果ではない。

## 裏取り・注意点

- 論文は、シミュレーション誤りでの事前学習が実際のエージェント履歴へそのまま転移しなかったと報告しており、実トレースでは実データのfoldで学習した特徴モデルの方が強かったとしている。したがって、模擬環境の改善値を実運用での改善保証として扱えない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。著者はPayal Fofadiya、Darshan Fofadiya、Kartik Jain、Sunil Tiwari。

## 変更履歴

- 2027-01-02: 初回登録
