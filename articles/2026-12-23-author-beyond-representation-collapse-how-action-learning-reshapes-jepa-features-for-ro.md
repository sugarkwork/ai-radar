---
name: "Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation"
genre: "article"
url: "https://arxiv.org/abs/2612.39328"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "記載された成功率・比較結果は論文著者による評価報告で、独立再現は確認していない。論文で示すLIBEROとPiperの設定・結果の範囲に限られ、他のロボットや条件での再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136156647458324882"]
fetched_at: "2026-12-24T18:47:11.947144+00:00"
---

# Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation

## テーマ

- JEPAの特徴表現がロボット操作にどう役立つかを調べ、特徴分布のGaussian一致度や有効ランクだけでは操作性能を予測できないこと、行動学習時の視覚エンコーダ適応が操作性能に関係することを検討する。

## 著者の主張

- 著者らは、連続する2時点の視覚・固有受容観測とタスクIDを使い、8ステップ分の行動を予測するタスク条件付きアクションヘッドを提案。視覚エンコーダをエンドツーエンドで適応させる構成や、履歴リーダーとグリッパーリーダーによる補正も評価した。論文の報告では、LIBEROの40タスクでベース方策の平均成功率が凍結特徴の54.77%から86.82%へ上昇し、履歴・グリッパーリーダーを加えた構成は主評価プロトコルで91.54%。Piper実機の3タスクでは120試行中101回成功と報告している。これらは論文著者の実験結果である。

## 裏取り・注意点

- 論文本文には、事前学習・適応設定、SIGRegの有無、評価対象、LIBEROの50開始状態/タスク、学習seed数や評価上の制約が記載されている。著者らはSIGRegを微調整中も保持すると特徴分布の一致度は改善する一方、9組のseed評価で成功率が低下したと報告している。評価結果の独立再現や、公開実装の動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v1）: https://arxiv.org/html/2612.39328v1

## 変更履歴

- 2026-12-24: 初回登録
