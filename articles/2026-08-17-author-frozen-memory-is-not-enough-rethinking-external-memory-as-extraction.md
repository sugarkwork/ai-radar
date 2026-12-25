---
name: "Frozen Memory Is Not Enough: Rethinking External Memory as Extraction"
genre: "article"
url: "https://arxiv.org/abs/2608.17050"
published: "2026-08-17"
flags: ["unverified"]
risk_notes: "独自用語集や対話記録への適用効果は未確認。報告された同等スコアは特定のモデル構成と評価条件に限られる。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Trtd6Trtd/status/2133459932171170035"]
fetched_at: "2026-12-25T06:01:10.692337+00:00"
---

# Frozen Memory Is Not Enough: Rethinking External Memory as Extraction

## テーマ

- Engram型の外部メモリを異なる言語モデル間で再利用する研究。学習済みメモリを固定し、移行先の内部表現に合わせて読み出し役を学習する。

## 著者の主張

- 著者らは、LLaMA 2由来のメモリをMistralへ移し、2層・4分岐の読み出し役を学習した条件で、Mistral用メモリを学習した条件と質問応答の平均正解率がともに38.5%だったと報告している。読み出し役に互換性がある場合は、追加学習なしでも38.3%だったという。

## 裏取り・注意点

- 論文v6の表2で比較値を確認。対象はMistral-7B-v0.3、5種類の質問応答ベンチマーク。学習した条件の予算はメモリ側1,000万、読み出し側2,000万トークン。対照のメモリなしは32.1%。著者らは他のタスクで効果が一様ではないことも報告している。任意のモデルへの無条件の移植や、対話記録での実用性は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv原論文（初回公開2026年8月17日、確認時点の最新版v6は11月1日）。手法と比較条件は本文3節、4.3節、表2を参照。https://arxiv.org/html/2608.17050

## 変更履歴

- 2026-12-25: 初回登録
