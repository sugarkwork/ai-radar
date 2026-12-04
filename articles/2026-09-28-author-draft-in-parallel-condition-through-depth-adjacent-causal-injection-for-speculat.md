---
name: "Draft in Parallel, Condition Through Depth: Adjacent Causal Injection for Speculative Decoding"
genre: "article"
url: "https://arxiv.org/abs/2609.36173"
published: "2026-09-28"
flags: ["unverified"]
risk_notes: "スループットと受理長の数値は論文著者による実験結果の報告であり、独立した再現確認はしていない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2119598854936961382"]
fetched_at: "2026-12-04T10:32:35.491627+00:00"
---

# Draft in Parallel, Condition Through Depth: Adjacent Causal Injection for Speculative Decoding

## テーマ

- 投機的デコーディングでは、複数トークンを並列に予測するドラフターの候補が互いに整合しないと、検証時に受理される連続部分が短くなりうる。論文は、隣接する先行トークンの予測特徴を後続位置へ層ごとに渡すDSpineを提案する。

## 著者の主張

- 著者らは、各層で隣接位置間の因果的な情報注入を行いながら全位置を並列更新する手法を説明している。論文の要約によると、Qwen3-8Bの温度0で7ベンチマーク平均の受理長はDFlashの3.77に対し4.82（27.8%増）、SGLangのサービング試験ではDFlash比で平均23.3%高いスループットだった。これらは論文著者が報告する評価結果。

## 裏取り・注意点

- arXivの要約で手法、評価対象、数値を確認した。論文ページには実験結果の記載があるが、この登録では独立再現を確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要約、著者、投稿履歴）: https://arxiv.org/abs/2609.36173

## 変更履歴

- 2026-12-04: 初回登録
