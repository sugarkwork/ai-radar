---
name: "The Gauge of Low-Precision Fast Matrix Multiplication"
genre: "article"
url: "https://arxiv.org/abs/2612.50850"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "評価値は論文の著者らによる報告であり、独立した再現確認はしていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138964821894693186"]
fetched_at: "2027-01-01T13:39:28.536809+00:00"
---

# The Gauge of Low-Precision Fast Matrix Multiplication

## テーマ

- FP8などの低精度演算を使う高速行列乗算で、入力行のスケール差が丸め誤差に与える影響と、その軽減手法を検討する論文。

## 著者の主張

- 著者らは、行ごとに正規化してからブロックを混合し、乗算後にスケールを戻す手法と、層ごとに混合係数をオフライン調整する手法を説明している。論文の要旨では、8種の6B〜14Bモデルで、基準となる高速FP8に対する長文脈FP8のBF16出力とのKL divergenceが集計で約35%低下し、NVIDIA H20でのprefill遅延が融合標準FP8比で約5%低下したと報告している。

## 裏取り・注意点

- arXiv掲載の要旨と提出履歴で内容および公開日を確認。数値は著者らの論文内報告で、独立実測や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.50850

## 変更履歴

- 2027-01-01: 初回登録
