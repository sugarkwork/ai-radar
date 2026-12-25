---
name: "C-Looped-DiTs: Compressed Looped Diffusion Transformers for Efficient Text-to-Image Synthesis"
genre: "article"
url: "https://arxiv.org/abs/2612.23492v1"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "計算量40%削減とベンチマーク性能は論文著者らの報告であり、ここでは独立に再現・検証していない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ArmorF23679/status/2133175792880513355"]
fetched_at: "2026-12-25T21:49:00.328121+00:00"
---

# C-Looped-DiTs: Compressed Looped Diffusion Transformers for Efficient Text-to-Image Synthesis

## テーマ

- テキストから画像を生成するLo​​oped Diffusion Transformerの計算負荷を抑えるため、ループ処理の前に画像トークンを圧縮し、処理後に展開するC-Looped-DiTを提案する論文。

## 著者の主張

- 著者らは、低複雑度領域を優先するエントロピーに基づく領域グルーピングを圧縮モジュールに用いると説明している。Lo​​oped-DiT-B/16を基にしたC-Looped-DiT-B/16について、GenEval、DPG、SpatialGenEvalで同等の性能を保ちつつ、サンプリング時の総計算量を40%削減したと報告している。

## 裏取り・注意点

- 論文ページの要旨と投稿履歴を確認。上記の性能・計算量は著者らの報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.23492v1

## 変更履歴

- 2026-12-25: 初回登録
