---
name: "MMFlash: Faster Speculative Decoding for Vision-Language Models"
genre: "article"
url: "https://arxiv.org/pdf/2611.18482"
published: "2026-11-13"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:09:33.815275+00:00"
---

# MMFlash: Faster Speculative Decoding for Vision-Language Models

## テーマ

- MMFlashは視覚言語モデル向けの投機的デコード手法。画像の有無による次トークン分布のKLダイバージェンスを使い、視覚情報への依存度を推定する。

## 著者の主張

- 著者は視覚依存度が高く予測の難しいトークンの学習重みを増やす手法を提案。長い動画では疎な注意機構を利用する。論文では最大3.58倍の高速化を報告している。

## 裏取り・注意点

- 論文PDFで手法と報告値を確認。実用性・再現性は未確認。高速化率は著者の評価条件に依存する。公式READMEには学習・推論手順があるが、本項目の対象は論文PDF。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文PDF](https://arxiv.org/pdf/2611.18482) · [arXiv書誌情報](https://arxiv.org/abs/2611.18482) · [著者の公式リポジトリ](https://github.com/fscdc/MMFlash)

## 変更履歴

- 2026-12-22: 初回登録
