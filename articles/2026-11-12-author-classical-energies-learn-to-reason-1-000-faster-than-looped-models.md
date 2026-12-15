---
name: "Classical Energies Learn to Reason 1,000× Faster than Looped Models"
genre: "article"
url: "https://arxiv.org/abs/2611.17309v1"
published: "2026-11-12"
flags: []
type: "article"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2121647269472792958"]
fetched_at: "2026-12-15T22:45:49.624735+00:00"
---

# Classical Energies Learn to Reason 1,000× Faster than Looped Models

## テーマ

- Hopfield–Tank型のエネルギー関数を使う制約パズル向け手法CRAM（Compact Reasoning Associative Memory）について、学習と推論の仕組み、ループ型モデルとの比較を報告する研究論文。

## 著者の主張

- 著者らは、解答済みパズルのエネルギーを下げ、誤った解や負例のエネルギーを上げる擬似尤度学習により、推論軌跡を通じた逆伝播をせずに学習できると説明している。推論では、問題の手掛かりを固定し、残りをランダムに埋めた複数の探索系列からセル単位でエネルギーを下げ、学習解から定めた停止閾値に達した系列で終了する。論文はSudoku-ExtremeとMaze-Uniqueでの学習時間、精度、ループ型ベースラインとの演算量比較を報告する。これらは論文中の著者らの実験報告であり、一般的な推論能力や他のタスクでの性能を示すものではない。

## 裏取り・注意点

- arXiv掲載の論文本文に手法と実験条件の記載があるため、論文自体を手順・技術情報の出典として登録。ここで独立した再現実験や実用性の確認はしていない。著者ら自身も、CRAMは汎用推論モデルではなく、評価した制約パズルでの高精度はより難しい課題へのスケーリングを示さないと述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文 v1: https://arxiv.org/abs/2611.17309v1
本文: https://arxiv.org/html/2611.17309v1

## 変更履歴

- 2026-12-15: 初回登録
