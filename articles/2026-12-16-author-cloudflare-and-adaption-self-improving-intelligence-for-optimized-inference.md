---
name: "Cloudflare and Adaption: Self-Improving Intelligence for Optimized Inference"
genre: "model-serving"
url: "https://huggingface.co/blog/adaptionlabs/cloudflare-adaption-self-improving-intelligence"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2134899286550962667"]
fetched_at: "2026-12-21T07:13:44.935728+00:00"
---

# Cloudflare and Adaption: Self-Improving Intelligence for Optimized Inference

## テーマ

- AutoScientistを使ったSGLangの推論サービング設定の自動探索。モデル、負荷、性能要件を指定し、設定の提案、デプロイ、測定を繰り返す。過去の探索で得た知見も次の探索に利用する。

## 著者の主張

- Adaptionの著者らは、NVIDIA B200を8基搭載した単一サーバーで評価し、既定設定比のユーザー当たり生成速度がDeepSeek-V3.2で73%、GLM-5.3-Flashで62%、GLM-5.2で50%、GLM-5.3で33%向上したと報告。GLM-5.2とGLM-5.3では公開専門家設定をそれぞれ約5%、9%上回ったという。64並列、入力8K・出力1Kの比較では、AutoScientistが2試行、Codex CLIが10試行で速度と遅延の制約を満たしたと報告している。

## 裏取り・注意点

- 記事の公開日、評価環境、比較表を確認。比較表の制約はp95初回トークン遅延8秒以下、p95全体遅延35秒以下。OpenCodeとPrime Agentの最高速度の設定は初回トークン遅延の制約を超えたと記載されている。数値は著者の報告であり、独立実測ではない。設定値の完全な一覧や探索コードの提供は記事から確認できない。unverified。実用性・再現性は未確認で、異なる負荷や機器で同じ改善率が得られるかは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Dhruv Naik、Sudip RoyによるHugging Face掲載記事 https://huggingface.co/blog/adaptionlabs/cloudflare-adaption-self-improving-intelligence 。記事が示す原掲載先 https://adaptionlabs.ai/blog/cloudflare-and-adaption-self-improving-intelligence-for-optimized-inference

## 変更履歴

- 2026-12-22: 初回登録
