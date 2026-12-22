---
name: "VideoEvolve: Co-Evolving Memory and Retrieval for Long Video Understanding"
genre: "article"
url: "https://arxiv.org/abs/2610.10183"
published: "2026-10-07"
flags: ["unverified"]
risk_notes: "実装の動作や再現性は独立に確認していない。ベンチマークでの有効性は論文著者らの報告。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135052282613924350"]
fetched_at: "2026-12-21T17:35:48.575781+00:00"
---

# VideoEvolve: Co-Evolving Memory and Retrieval for Long Video Understanding

## テーマ

- 長尺動画理解で、何をメモリに保存するかと、保存内容をどう検索するかを一緒に改善する手法。

## 著者の主張

- 著者らはVideoEvolveを提案。低フレームレートの概観から固定の階層型Base Memoryを作り、Memory Evolverが選択的に情報を追加する。Retrieval Evolverは階層ナビゲーションや検索、必要に応じた動画の再確認を使って回答する。学習では検索側を固定してメモリ側を更新し、更新メモリを固定して検索側を更新するサイクルを交互に実施する。BEFはメモリのみの場合と動画再確認を許す場合の診断から両側の学習配分を調整し、CEFは能力別の診断に基づいて次の学習対象を調整する。著者らは複数の長尺動画理解ベンチマークで評価したと報告している。

## 裏取り・注意点

- 方法と学習手順は論文本文のMethod節に記載されている。ベンチマーク上の性能は著者らの論文内報告であり、独立した再現確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文およびarXivの書誌情報。

## 変更履歴

- 2026-12-22: 初回登録
