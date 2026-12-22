---
name: "SERAG: SEmantical and Relational approach for Anomaly detection on knowledge Graphs"
genre: "article"
url: "https://hal.science/hal-05918402v1"
published: "2026-10-14"
flags: ["unverified"]
risk_notes: "数値はICEWS18の一部とGPT-4.1生成の合成異常を使った論文記載の評価結果で、専門家が確認した実在の誤りへの性能や他の条件での再現性を示すものではありません。著者らは比較対象を既存手法の適応実装とし、教師信号の条件も異なると記載しています。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135057496360231356"]
fetched_at: "2026-12-21T17:26:01.214048+00:00"
---

# SERAG: SEmantical and Relational approach for Anomaly detection on knowledge Graphs

## テーマ

- 知識グラフの事実候補を、ラベルから計算する意味的スコアと、R-GCNによるグラフ近傍の関係的スコアで評価し、標準化・校正して融合するSERAGを提案する研究。

## 著者の主張

- 著者らはICEWS18の一部に対する語彙制約付き合成異常の評価で、異常割合10%のテストAUPRCがpooled分割で0.321、chronological分割で0.258だったと報告しています。比較した最も高い適応ベースラインはそれぞれ0.159、0.146。融合は各分岐単独より平均テストAUPRCを改善し、pooled分割で改善幅が大きく、chronological分割では小さかったと述べています。

## 裏取り・注意点

- 論文本文で手法と実験設定を確認。異常ラベルのないICEWS18からGPT-4.1で合成負例を作成し、観測済み事実との一致候補を除外していますが、候補すべてが事実誤りである保証はないと著者ら自身が明記しています。結果は当該データ部分・生成手順・評価プロトコルに関する著者報告であり、独立実測ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- HAL掲載論文: https://hal.science/hal-05918402v1
論文本文（同一論文の著者版）: https://arxiv.org/abs/2611.18640

## 変更履歴

- 2026-12-22: 初回登録
