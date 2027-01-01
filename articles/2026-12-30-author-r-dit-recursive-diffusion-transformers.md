---
name: "R-DiT: Recursive Diffusion Transformers"
genre: "image-gen"
url: "https://arxiv.org/abs/2612.48479"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "FIDとGenEvalの数値は論文著者の報告であり、この確認では独立再現していない。X投稿の「ICLR 2027採択」は確認したarXiv資料に記載がなく、採択状況は未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hojung7281/status/2138573665218502859"]
fetched_at: "2026-12-31T23:14:07.536987+00:00"
---

# R-DiT: Recursive Diffusion Transformers

## テーマ

- 拡散モデルの計算量・モデル容量のスケーリングに、再帰深度を加えるRecursive Diffusion Transformer（R-DiT）を提案する研究論文。

## 著者の主張

- 著者らは、共有Transformerブロックで隠れ表現を繰り返し更新し、拡散時刻と再帰時刻の両方に条件づける「recursion modulation」を導入したと説明している。また、固定計算予算のもとで軌道ごとに再帰計算量を変えるtime-adaptive recursionを提案。論文要旨ではImageNet 256×256で1ブロック時FID 2.25、3ブロック時FID 1.65、text-to-imageでGenEval 13.46から81.12への改善を報告している。これらは著者による実験結果の記述。

## 裏取り・注意点

- arXivの論文ページで題名、著者、2026-12-30の提出日、要旨およびコードへのリンク掲載を確認。数値結果は独立実測しておらず、再現条件や実用上の効果をこの確認だけで保証するものではない。X投稿のICLR 2027採択主張はarXivページでは確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.48479

## 変更履歴

- 2027-01-01: 初回登録
