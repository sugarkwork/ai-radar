---
name: "MMFlash: Faster Speculative Decoding for Vision-Language Models"
genre: "article"
url: "https://arxiv.org/abs/2611.18482"
published: "2026-11-13"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:08:59.113543+00:00"
---

# MMFlash: Faster Speculative Decoding for Vision-Language Models

## テーマ

- 画像・動画を入力する視覚言語モデルの投機的デコーディングを扱う研究。軽量ドラフターがトークンのブロックを提案し、対象モデルが並列検証する。視覚入力への依存度を学習時の損失に反映し、長い動画には疎な注意を利用する。

## 著者の主張

- 著者は、視覚依存度が低い群と高い群でドラフトの受理率が46%から22%に低下したと報告。複数のマルチモーダル評価で最大3.58倍の損失のないデコード高速化を報告している。速度は著者の評価条件に依存する。

## 裏取り・注意点

- 公開論文の要旨と公式READMEを照合した。READMEではドラフトモデルを対象モデルと組み合わせ、SGLang 0.5.23またはvLLM 0.33.0で配信する例を掲載。配信例はQwen3.5-4Bと対応するMMFlashドラフトを指定する。速度は著者報告であり独立実測は未実施。READMEの速度値は論文要旨と異なるため、ここでは論文要旨の値を採用した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文](https://arxiv.org/abs/2611.18482)／[論文PDF](https://arxiv.org/pdf/2611.18482)／[公式GitHub README](https://github.com/fscdc/MMFlash)／[著者のプロジェクトページ](https://fscdc.github.io/MMFlash/)

## 変更履歴

- 2026-12-22: 初回登録
