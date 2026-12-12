---
name: "MACaQ: Fast, Model Agnostic Calibrated Quantization for Low-Precision Weights and Activations"
genre: "article"
url: "https://arxiv.org/abs/2611.10649"
published: "2026-11-07"
flags: ["unverified"]
risk_notes: "性能・品質の数値は論文著者の実験報告であり、独立に再現・検証していない。"
type: "article"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/ai_hakase_/status/2121393437375181031"]
fetched_at: "2026-12-12T21:22:21+00:00"
---

# MACaQ: Fast, Model Agnostic Calibrated Quantization for Low-Precision Weights and Activations

## テーマ

- MACaQは、線形層ごとに独立して適用するMXFP4 W4A4の事後量子化手法。論文では、活性値にオンラインのチャネル単位スケーリングとブロックHadamard変換を適用し、対応する逆変換を重みに取り込む設計を説明している。

## 著者の主張

- 著者らは、各層を個別に処理することで層間の変換伝播を避け、レイヤー単位のストリーミング量子化を可能にすると説明している。また、Hessianを考慮したFlip-RefinementでFP4コードを隣接する表現値へ調整する。論文の実験報告では、Qwen3-32BのvLLM推論で純粋なMXFP4に対するオーバーヘッドは2.3%、Llama-3-8Bでは既存手法と同等の最良perplexityに約11分の1の量子化時間で到達したとしている。これらは著者の報告値で、独立実測ではない。

## 裏取り・注意点

- 論文の量子化手順は、(1)チャネル単位のバランス調整、(2)ブロックHadamard回転、(3)Hessian重み付きブロック指数選択、(4)FP4コードのFlip-Refinement。これは論文に記載された手法であり、実機での動作や再現性は確認していない。論文は、層をまたぐ誤差補償ができないこと、最小規模の評価モデルではオンライン変換のオーバーヘッドが8%に達したことも限界として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文（arXiv:2611.10649v2）。論文ページの提出履歴には初回提出日が2026年11月7日と表示されている。

## 変更履歴

- 2026-12-12: 初回登録
