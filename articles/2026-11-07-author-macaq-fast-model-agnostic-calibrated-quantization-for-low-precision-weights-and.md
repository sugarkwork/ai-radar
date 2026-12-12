---
name: "MACaQ: Fast, Model Agnostic Calibrated Quantization for Low-Precision Weights and Activations"
genre: "article"
url: "https://arxiv.org/pdf/2611.10649"
published: "2026-11-07"
flags: ["unverified"]
risk_notes: "論文中の実験結果・速度・品質・メモリ使用量は著者らの報告であり、ここでは独立再現していない。"
type: "article"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/ai_hakase_/status/2121393437375181031"]
fetched_at: "2026-12-12T21:21:30.073611+00:00"
---

# MACaQ: Fast, Model Agnostic Calibrated Quantization for Low-Precision Weights and Activations

## テーマ

- MACaQは、各線形層を独立に処理するMXFP4 W4A4の事後学習量子化手法。論文には、チャネルごとのスケーリング、32要素単位のブロックHadamard変換、Hessianに基づくブロック指数選択、FP4コードのFlip-Refinementという処理手順が記載されている。

## 著者の主張

- 著者らは、層をまたぐ変換伝播を避けて一層ずつ量子化でき、論文記載の実験でQwen3-32BのvLLM推論時オーバーヘッドが2.3%、122Bパラメータモデルを32.5 GB GPUメモリで64分で量子化できたと報告している。これらは論文の著者による実験結果の記述であり、独立実測として確認したものではない。

## 裏取り・注意点

- 論文PDF自体を手法の一次資料として確認。arXivの記録では2026-11-07投稿、2026-11-11改訂のv2。Huawei CSL公式リポジトリREADMEはMACaQをGGUF・Diffusers・vLLM・PyTorch等で扱う実装プロジェクトとして紹介し、Python 3.12やバックエンド別の利用案内、Apache-2.0ライセンスを記載している。PDFの手法説明とリポジトリの実装・利用情報は別資料であり、この論文自体には再現用の完全な環境構築手順はない。実用性や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文PDF: https://arxiv.org/pdf/2611.10649
arXiv記録・公開日: https://arxiv.org/abs/2611.10649
Huawei CSL公式リポジトリREADME: https://github.com/huawei-csl/MACaQ

## 変更履歴

- 2026-12-12: 初回登録
