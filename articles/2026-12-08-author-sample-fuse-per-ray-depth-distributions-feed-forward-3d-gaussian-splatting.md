---
name: "Sample&Fuse: Per-Ray Depth DistributionsでFeed-Forward 3D Gaussian Splattingのレンダリングを改善"
genre: "article"
url: "https://arxiv.org/abs/2612.13496"
published: "2026-12-08"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130814763848417628"]
fetched_at: "2026-12-28T07:30:54.435359+00:00"
---

# Sample&Fuse: Per-Ray Depth DistributionsでFeed-Forward 3D Gaussian Splattingのレンダリングを改善

## テーマ

- Feed-Forward 3D Gaussian Splattingの新規視点レンダーで、入力画像に写っている細部が失われる問題を扱う研究論文。

## 著者の主張

- 論文では、対象レイ上のGaussianの合成重みから複数の候補深度を取り、その深度を入力ビューへ投影して色をサンプリングし、元のレンダーと学習済みネットワークで融合するSample&Fuseを提案している。著者らは、同一レンダー上で評価した拡張手法の中で最高PSNRを得たこと、6入力ビュー時に未学習のバックボーンでLPIPSを平均38%低減したこと、新しいデータセットと4Kレンダーへのゼロショット転移を報告している。これらは論文中の著者らの評価結果であり、独立実測ではない。

## 裏取り・注意点

- 手法と数値はarXiv掲載論文の要旨で確認。論文が述べる改善は評価対象のレンダーや条件に基づく報告であり、すべてのシーンや入力画像での改善を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.13496

## 変更履歴

- 2026-12-28: 初回登録
