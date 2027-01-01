---
name: "AngelSpec: Towards Real-World High Performance Inference with Speculative Decoding"
genre: "article"
url: "https://arxiv.org/abs/2607.25852"
published: "2026-07-28"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2126121839088804122"]
fetched_at: "2027-01-01T08:37:02.893877+00:00"
---

# AngelSpec: Towards Real-World High Performance Inference with Speculative Decoding

## テーマ

- LLM推論の投機的デコードで、複数トークン予測（MTP）とブロック並列デコードを組み合わせる学習・推論フレームワーク AngelSpec を扱う。

## 著者の主張

- 著者らは、会話向けMTPドラフターとコード・数学向けブロック拡散ドラフターを用途別に学習し、DFlyではハイブリッドなターゲット条件付けと前トークン条件付きARヘッドを組み合わせたと説明する。さらに、バッチ内で検証計算を配分する方式を提案。論文のHy3系列評価では、Hy3-A21Bの平均受理長が約30%増加し、試験した並列度4〜64で自己回帰デコード比1.98〜2.40倍、DFlash比10.5〜11.8%高いスループットを報告している。これらは論文中の著者報告値で、別環境での再現を示すものではない。

## 裏取り・注意点

- 論文ページで公開日と要旨を確認。性能値は論文内の評価条件に基づく著者の報告として記載し、一般環境で同じ効果が得られるとは判断できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2607.25852

## 変更履歴

- 2027-01-01: 初回登録
