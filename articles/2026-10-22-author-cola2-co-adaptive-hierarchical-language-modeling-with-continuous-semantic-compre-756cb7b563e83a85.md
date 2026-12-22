---
name: "Cola2: Co-Adaptive Hierarchical Language Modeling with Continuous Semantic Compression and Balanced Discrete Generation"
genre: "article"
url: "https://hongcanguo.github.io/Cola2/"
published: "2026-10-22"
flags: ["unverified"]
risk_notes: "60.10の8タスク平均などの性能値は著者らの報告で、独立に再現・検証した結果ではない。プロジェクトページはモデルが未収束であるとし、比較対象は異なる学習レシピ・トークナイザー・トークン計数規則を使うため、生成方式だけの効果を分離した比較ではないと説明している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2122241723376271367"]
fetched_at: "2026-12-21T18:04:17.789585+00:00"
---

# Cola2: Co-Adaptive Hierarchical Language Modeling with Continuous Semantic Compression and Balanced Discrete Generation

## テーマ

- 連続潜在表現で意味を圧縮し、離散トークンで文章を生成する階層型言語モデルCola2の研究概要。プロジェクトページでは、意味圧縮、再構成と自由生成のバランス、連続表現と離散生成器の協調学習を扱う。

## 著者の主張

- プロジェクトページと論文要旨によると、Cola2は文章を意味スパンに動的分割し、負のフィードバックで圧縮率を制御する。デコーダーはクリーン・ノイズ付き・ドロップされた潜在表現の条件で学習し、classifier-free guidanceで再構成と自律生成のバランスを調整する。トークン予測の勾配はエンコーダーへ伝え、Flow Matchingによる潜在事前分布の学習はstop-gradientで表現学習から分離する。著者らは、346.03B source tokensで未収束チェックポイントが8タスク平均60.10となり、HellaSwagとStoryClozeでLlama-3-8Bを上回ったと報告している。これらは著者らの実験結果・解釈として扱う。

## 裏取り・注意点

- プロジェクトページは論文著者・所属とYan Zeng氏のProject Lead表記を掲載しており、arXivの書誌情報で2026-10-22の投稿日を確認した。性能値は独立実測ではなく、ページ自身がモデルの未収束を明記している。また比較モデルは学習レシピ、トークナイザー、トークン計数規則が異なるとページに注記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- プロジェクト記事（手法・著者らの主張・評価上の注意）: https://hongcanguo.github.io/Cola2/\narXiv論文ページ（書誌情報・公開日・要旨）: https://arxiv.org/abs/2610.31305

## 変更履歴

- 2026-12-22: 初回登録
