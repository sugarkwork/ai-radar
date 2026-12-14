---
name: "Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve"
genre: "article"
url: "https://arxiv.org/abs/2403.02310"
published: "2024-03-04"
flags: ["unverified"]
risk_notes: "投稿の段階的な学習手順は投稿者の提案であり、この論文自体がその全手順を提示・検証したものではない。性能向上の数値は論文著者の評価結果で、独立した再測定ではない。手順の実用性・再現性は未確認（unverified）。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/GonnabeNikhil/status/2132083480960118906"]
fetched_at: "2026-12-14T07:37:24.554626+00:00"
---

# Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

## テーマ

- LLM推論サーバーでprefillとdecodeを同時に扱う際のスループットと遅延のトレードオフ、およびSarathi-Serveのスケジューリング方式を扱う論文。

## 著者の主張

- 論文著者は、prefillをほぼ同じ長さのチャンクに分割し、進行中のdecodeを止めずに新規要求をバッチへ加えるstall-free scheduleを提案する。論文の要旨では、この方式でバッチサイズを大きくしつつ遅延への影響を抑えられると説明し、特定のモデル・GPU構成でvLLMとの比較性能を報告している。これらの効果と数値は著者の記述・評価結果である。

## 裏取り・注意点

- 候補投稿者は、推論経路の理解、簡易サーバーの構築、バッチングと計測、KV cache管理、スケジューラー、GPU最適化、分散推論へ進む学習手順を提案している。複数の論文・実装も参考資料として挙げる。これは投稿者の推奨手順であり、arXiv記事がこの学習手順全体を定めたり有効性を検証したりしたという意味ではない。実機での動作、手順の再現性・実用性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文「Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve」。https://arxiv.org/abs/2403.02310

## 変更履歴

- 2026-12-14: 初回登録
