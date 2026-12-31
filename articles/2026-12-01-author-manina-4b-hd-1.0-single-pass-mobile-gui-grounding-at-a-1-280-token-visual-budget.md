---
name: "Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget"
genre: "article"
url: "https://arxiv.org/abs/2612.00985"
published: "2026-12-01"
flags: ["unverified"]
risk_notes: "評価値およびiOSWorldの結果は論文著者による報告であり、独立した再現確認ではない。論文の対象は画面上のGUI要素の位置特定モデルであり、投稿文にあるESP32経由のiPhone操作全体や「Claude CodeとCodexが操作できる」という構成の根拠としては扱わない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Jackmudr/status/2138488187731542153"]
fetched_at: "2026-12-31T10:14:07.833060+00:00"
---

# Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget

## テーマ

- Manina-4B-HD-1.0によるモバイルGUIの単一パス視覚的位置特定。

## 著者の主張

- 著者は、画面あたり最大1,280 visual tokensの単一パス処理でScreenSpot-v2のモバイル評価501件中485件（96.81%）を達成したと報告している。また、iOSWorldのネイティブiOSタスク133件では、モデルをgpt-4o-2024-11-20と組み合わせ、Vision-Only条件でタスク完了率26.3%と報告している。これらは論文内の著者報告である。

## 裏取り・注意点

- arXivページで著者Henry Yuan、論文題名、公開日を確認。投稿文の96.81%という数値は論文要旨と一致する。論文はGUI位置特定モデルの技術報告であり、投稿文にあるESP32、AirPlay、npmパッケージによる端末操作の手順をこの論文の記載として確認したものではない。評価の独立再現や実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.00985

## 変更履歴

- 2026-12-31: 初回登録
