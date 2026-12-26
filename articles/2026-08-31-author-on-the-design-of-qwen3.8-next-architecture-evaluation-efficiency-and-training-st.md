---
name: "On the Design of Qwen3.8-Next Architecture: Evaluation, Efficiency, and Training Stability"
genre: "article"
url: "https://arxiv.org/abs/2608.30320"
published: "2026-08-31"
flags: ["unverified"]
risk_notes: "性能・効率・安定性に関する数値や結論は論文内の著者報告であり、独立検証済みとは確認していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124005392464113910"]
fetched_at: "2026-12-26T09:19:20.302736+00:00"
---

# On the Design of Qwen3.8-Next Architecture: Evaluation, Efficiency, and Training Stability

## テーマ

- Qwen3.8-Flash-Nextのモデル構成と設計上のアブレーションを扱う論文。Gated DeltaNetとglobal attentionの混在、Qwen Sparse Attention、4分岐のGated Residual、ホストメモリから参照するn-gram embedding、およびMuon optimizerを説明する。

## 著者の主張

- 著者らは、125Bパラメータでトークンあたり6Bを活性化し、追加の51Bパラメータを持つn-gram embedding tableをアクセラレータ外に置く構成を報告している。14の事前学習ベンチマークで、先行モデルに対して8項目で上回り、残りでは最大2.6ポイント下回ったと述べる。また、設計変更とMuon optimizerが学習率・バッチサイズの最適値や安定性に影響したと報告している。これらは論文の記載に基づく著者の主張・評価結果。

## 裏取り・注意点

- 論文ページと要旨で題名、arXiv ID、2026-08-31の投稿日、概要を確認した。ベンチマークや効率の記述は論文内の評価報告であり、独立した再現・実機検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2608.30320

## 変更履歴

- 2026-12-26: 初回登録
