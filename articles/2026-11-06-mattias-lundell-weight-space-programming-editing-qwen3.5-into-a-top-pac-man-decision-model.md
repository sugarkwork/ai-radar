---
name: "Weight-space programming: editing Qwen3.5 into a top Pac-Man decision model"
genre: "article"
url: "https://opper.ai/blog/jevlar-weight-space-programming"
published: "2026-11-06"
author: "Mattias Lundell"
flags: ["unverified"]
risk_notes: "スコア、実験結果、約50ドルのGPU費用などは記事著者の報告であり、今回独立に再現・検証していない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120442118183206957"]
fetched_at: "2026-12-02T06:04:24.735581+00:00"
---

# Weight-space programming: editing Qwen3.5 into a top Pac-Man decision model

## テーマ

- Qwen3.5の重みを記録した活性値から直接編集する「weight-space programming」をJevManのPac-Man意思決定タスクに適用した記事。著者は、勾配降下を使わずに0.8Bモデルで設計した編集レシピを4Bモデルに再適合し、100ゲームの平均スコア3604を得たと報告している。

## 著者の主張

- 記事によると、4Bモデルでは重みの0.69%を編集し、危険な選択肢の優先表示、注意ヘッドやニューロンの編集、1536件の練習位置で適合した線形読み出し補正を組み合わせた。著者は、100ゲームで3604±314、54 msの回答時間を報告する。また、同じ重みでも遅いサービングではスコアが低く、実時間ベンチマークでは回答遅延が結果を大きく左右したとしている。

## 裏取り・注意点

- 記事本文で、編集の構成、再適合方法、練習データと評価の区別、複数ゲームでの測定、失敗した試みを確認した。記事はJevManの独自ベンチマークと著者らの実験報告であり、今回スコアや手法を独立に再現していない。記事自身も24ゲーム平均には大きな実行間変動があると述べており、スコアは提示された条件・サービング環境に依存する。記事内の参考資料として、Weight-Space Programmingの研究説明とJevManベンチマークを参照できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日・著者・手法・実験条件・結果）: https://opper.ai/blog/jevlar-weight-space-programming
Weight-Space Programmingの背景資料: https://rikiyat.github.io/blog/weight-space-programming/
JevManベンチマーク: https://opper.ai/jevman-benchmark/

## 変更履歴

- 2026-12-04: 初回登録
