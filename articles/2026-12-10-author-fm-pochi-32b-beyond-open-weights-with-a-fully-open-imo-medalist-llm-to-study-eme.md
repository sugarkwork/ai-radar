---
name: "FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning"
genre: "article"
url: "https://arxiv.org/abs/2612.17241"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "IMO 2026で21/42点、IMO 2025で28/42点という結果と専門家による採点は論文著者らの報告。独立した再現・実機検証は確認していないため、結果の再現性や実用性能は未確認。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/crazyMLguy/status/2131896182184272298"]
fetched_at: "2026-12-14T07:43:18.843889+00:00"
---

# FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning

## テーマ

- Olmo-3.1-32B-Thinkを基盤にした32Bパラメータの数学推論モデルFM-Pochi-32Bと、その学習・評価過程を公開する研究論文。

## 著者の主張

- 著者らは、IMO 2026の全6問評価で21/42点、IMO 2025で28/42点を獲得し、解答を人間の数学専門家が採点したと報告している。また、評価に使った重みをIMO 2026の試験開始前に公開したと述べる。手法として、教師ありファインチューニング、マルチエージェントのオンポリシー全語彙蒸留、候補解を生成・検証・改良・選択する証明探索を挙げる。これらは論文著者らの記述・評価結果である。

## 裏取り・注意点

- arXivの論文ページで公開日と要旨を確認。論文はモデル重み、学習データ、コード、中間チェックポイント、推論トレース、採点記録、コンテナ化した推論用ハーネスを公開対象として挙げている。得点と専門家採点は著者らの報告であり、ここでは独立再現や実用性を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.17241

## 変更履歴

- 2026-12-14: 初回登録
