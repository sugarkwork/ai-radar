---
name: "Towards RL for Superhuman Text: Unslopping AI"
genre: "article"
url: "https://facebookresearch.github.io/RAM/blogs/unslop/"
published: "2026-09-01"
flags: ["unverified"]
risk_notes: "性能値や人手評価は記事著者の報告で、独立に再現・検証していない。著者もルーブリックがモデルに偏っている可能性や、専門家の文章を完全には測れていない点を述べている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135365250211856798"]
fetched_at: "2026-12-22T19:17:36.019659+00:00"
---

# Towards RL for Superhuman Text: Unslopping AI

## テーマ

- 専門家が書いた文章とモデル生成文を比較して評価ルーブリックを学習し、そのルーブリックを報酬として文章生成モデルを強化学習するRL-XARの手法。論文セクション、物語の続き、Wikipedia記事セクションを対象にした実験を記事で紹介している。

## 著者の主張

- 著者らは、専門家の文章をより高く評価するルーブリックをメタ最適化し、そのルーブリックで反復的に強化学習することで、標準的な評価ルーブリックより文章生成の質を改善できたと報告している。論文セクションと物語生成では大きな改善、Wikipediaセクションでは小幅な改善だったと記載。これらは記事中の著者報告である。

## 裏取り・注意点

- 記事は、専門家の文章例とモデル生成文を対にしてルーブリックを学習し、現在のモデルとの評価差を広げるようメタプロンプトを反復改訂、その後ルーブリックで強化学習する手順を説明している。実験ではデータ分割、使用モデル、評価方法も記載されているが、ここでは性能や人手評価を独立に再現していない。著者自身、ルーブリックのモデルへの偏りや専門家文章の評価精度に限界があり得ると記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Meta AI Research and Applied Machine Learning（RAM）公式ブログ「Towards RL for Superhuman Text: Unslopping AI」。

## 変更履歴

- 2026-12-22: 初回登録
