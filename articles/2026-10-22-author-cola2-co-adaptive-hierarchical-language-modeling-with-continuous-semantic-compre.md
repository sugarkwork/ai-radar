---
name: "Cola2: Co-Adaptive Hierarchical Language Modeling with Continuous Semantic Compression and Balanced Discrete Generation"
genre: "article"
url: "https://arxiv.org/abs/2610.31305"
published: "2026-10-22"
flags: ["unverified"]
risk_notes: "60.10の8タスク平均やLlama-3-8Bとの比較は論文・著者側ページが報告する実験結果であり、独立検証済みとは確認していない。著者側ページは、モデルが未収束であることと、理論上の計算削減が実用速度向上に直結するとは限らないことを記載している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2122241723376271367"]
fetched_at: "2026-12-21T18:03:52.918530+00:00"
---

# Cola2: Co-Adaptive Hierarchical Language Modeling with Continuous Semantic Compression and Balanced Discrete Generation

## テーマ

- 連続潜在表現でテキストの意味情報を圧縮し、潜在表現の生成と離散トークンによる文章化を協調させる階層型言語モデリング手法 Cola2 の研究論文。

## 著者の主張

- 論文では、テキストを意味的な可変長スパンに分割して連続潜在表現へ写像し、負のフィードバックで圧縮率を制御する手法を提案している。離散デコーダは潜在表現をクリーン・ノイズ付き・ドロップ状態で扱って学習し、classifier-free guidanceで潜在情報への追従と自律生成のバランスを調整する。トークン予測勾配は潜在表現を介してエンコーダを更新し、Flow Matchingによる潜在事前分布の学習はstop-gradientで表現学習から切り離す。著者らは346.03Bのソーストークンで学習した未収束チェックポイントが、8タスク平均60.10となり、HellaSwagとStoryClozeでLlama-3-8Bを上回ったと報告している。これは論文の報告値であり、独立実測として扱わない。

## 裏取り・注意点

- 論文の公開日はarXivで2026-10-22と確認。著者側プロジェクトページも手法と結果を説明している。著者側ページは現行システムが未収束で、理論上の計算量削減だけでは実際の生成速度向上を保証しないと説明している。投稿文の「完美平衡」などの強い評価語は裏付けられた事実として採用せず、論文の手法説明と報告結果に整理した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2610.31305
著者側プロジェクトページ: https://hongcanguo.github.io/Cola2/

## 変更履歴

- 2026-12-22: 初回登録
