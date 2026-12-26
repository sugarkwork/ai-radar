---
name: "Multimodal Audio-based Disease Prediction with Transformer-based Hierarchical Fusion Network"
genre: "article"
url: "https://arxiv.org/abs/2410.09289"
published: "2024-10-11"
flags: ["unverified"]
risk_notes: "論文ページは、COVID-19、パーキンソン病、病的構音障害の予測性能を著者らの実験結果として報告しています。ここでは独立再現や臨床での有効性を確認していません。arXivは臨床判断に使う際の注意を明記しています。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/arnaudmercier/status/2136839324570173884"]
fetched_at: "2026-12-26T15:03:49.846170+00:00"
---

# Multimodal Audio-based Disease Prediction with Transformer-based Hierarchical Fusion Network

## テーマ

- 複数の音響特徴領域をモダリティ内で統合した後、咳・呼吸・発話などモダリティ間でも統合する階層型Transformer「AuD-Former」を提案する研究論文。

## 著者の主張

- 著者らは、時間畳み込みと位置埋め込みの後、モダリティ内の自己注意で特徴表現を作り、モダリティ間の交差注意で融合表現を強化し、注意層と全結合層から予測する構成を説明しています。5つのデータセットを用いた3疾患の実験で既存手法を上回ったと報告しています。これは論文中の著者らの主張・実験報告です。

## 裏取り・注意点

- arXiv本文の方法論、データセット説明、実装詳細、結果の各節を確認できます。単一の実装配布物ではなく、論文自体がモデル構成と実験手順の出典です。独立再現や臨床現場での実用性は確認していません。arXivページは投稿論文がarXivによる査読を受けていないこと、および臨床判断や健康行動の根拠として文脈なしに依拠しないよう注意を記載しています。ページ上ではIEEE誌への採択・掲載情報も示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび同ページから開いた論文本文: https://arxiv.org/abs/2410.09289

## 変更履歴

- 2026-12-26: 初回登録
