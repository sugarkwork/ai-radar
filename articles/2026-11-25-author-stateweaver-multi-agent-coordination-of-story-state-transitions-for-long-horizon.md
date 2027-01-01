---
name: "StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation"
genre: "video-gen"
url: "https://arxiv.org/abs/2611.34290"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "評価結果は論文著者の報告であり、独立実測ではない。arXivの概要から確認できるのは手法の概略と複数ベンチマークでの著者報告までで、個別ベンチマークの順位や数値はここでは確認できていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126352857020629452"]
fetched_at: "2027-01-01T20:52:39.015382+00:00"
---

# StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation

## テーマ

- 長尺動画生成で、ショットをまたいだ視覚的一貫性と、出来事に応じた人物・物体の状態変化を保つためのマルチエージェント手法。

## 著者の主張

- 著者らは、レビューで見つけた状態の食い違いを参照アセットの具体的な要件に変換し、正しい部分を保ちながら対象属性の修正・再生成を導く「Active States」と、タスク・クリップ・修復ラウンドごとに実行コンテキストを分けて階層メモリで整理する「Hierarchical Collaboration」を提案している。確認済みの生成結果をアセット状態、ストーリー時刻、参照版に結び付け、後続ショットで再利用すると説明している。複数ベンチマークで既存手法を上回ったという評価も著者らが報告している。

## 裏取り・注意点

- arXiv掲載の論文概要で手法の構成と著者らによる評価報告を確認。性能の記述は論文著者の主張であり、ここでは独立に再現・測定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。2026-11-25投稿。

## 変更履歴

- 2027-01-01: 初回登録
