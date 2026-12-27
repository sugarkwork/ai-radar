---
name: "MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds"
genre: "article"
url: "https://arxiv.org/abs/2611.36484"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "面数・生成時間・エージェントのトークン数や所要時間の結果は論文著者らの実験報告であり、独立した再現・実用性確認は未確認。記載された性能は論文のデータセット、評価手順、GPUおよびエージェント構成に依存する。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maxdkhye/status/2131734295957897559"]
fetched_at: "2026-12-27T09:59:06.725383+00:00"
---

# MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds

## テーマ

- 画像1枚と目標面数から明示的な低ポリゴン三角形メッシュを生成し、エージェントが検査・修正・再利用できる3D制作ワークフローを扱う研究論文。

## 著者の主張

- 著者らは、MeshAxiom-Baseが頂点生成とトポロジー生成を分けて行い、開発用の500個のUEアセットで目標2,000・4,000・8,000面に対し平均1,978・4,188・8,837面を生成したと報告。4,000面設定ではNVIDIA H200 1基で生成時間の中央値が6.7秒だったとしている。また、低ポリゴン入力を使ったエクスポート、リギング、アセンブリの実験では、高密度入力に比べてエージェントのLLMトークン使用量が2〜32%少なく、所要時間が7〜76%短かったと報告している。論文に記載された実験結果であり、独立実測ではない。

## 裏取り・注意点

- arXiv本文では、学習データを20,000面未満のUEアセット60万件、開発セットを学習データと重複しないUEアセット500件と説明している。面数指定はsoftな学習条件で、出力面数が指定値と一致する保証ではない。論文はアセットライブラリ、推論コード、重みを公開済みと記し、学習コードと残りのワークフローツールは今後公開予定としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yonghao Yuほか, “MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds,” arXiv:2611.36484v1, 2026-11-26. https://arxiv.org/abs/2611.36484 — 論文本文: https://arxiv.org/html/2611.36484

## 変更履歴

- 2026-12-27: 初回登録
