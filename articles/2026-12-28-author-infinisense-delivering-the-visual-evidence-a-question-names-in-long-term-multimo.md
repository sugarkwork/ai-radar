---
name: "InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory"
genre: "article"
url: "https://arxiv.org/abs/2612.44183"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138001805627810130"]
fetched_at: "2026-12-29T22:37:58.791697+00:00"
---

# InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory

## テーマ

- 画像と会話を保存する長期マルチモーダル記憶において、質問が指定する画像と細部を回答モデルに渡すための研究論文。画像・テキストの埋め込みとBM25を併用して検索し、元画像を根拠として組み立てる。

## 著者の主張

- 著者は、検索用の画像キーを回答モデルには渡さず、画像枠の一部を再順位付けしたセッション画像に確保する方法を提案している。Locatorが質問中の対象に対応する保存画像を特定して不足分を追加し、Zoomerが必要な領域を指定して元画像から拡大切り抜きを追加する。著者の評価では、MemEyeで完全一致89.0、モデル判定の正答率79.8を報告している。

## 裏取り・注意点

- unverified：実用性・再現性は未確認。数値は著者が特定の回答モデル、判定モデル、ベンチマーク条件で報告した結果であり、独立実測ではない。著者によればMem-Galleryでは2つのサブエージェントによる測定可能な効果は確認されず、根拠の組み立て時間の中央値は2.3秒から44.2秒に増えた。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文の概要・公開日：https://arxiv.org/abs/2612.44183
論文本文・手法と評価：https://arxiv.org/html/2612.44183v1

## 変更履歴

- 2026-12-29: 初回登録
