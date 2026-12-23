---
name: "How ArisGlobal scaled generative AI inference on Amazon Bedrock"
genre: "article"
url: "https://aws.amazon.com/blogs/machine-learning/how-arisglobal-scaled-generative-ai-inference-on-amazon-bedrock/"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:50:59.512486+00:00"
---

# How ArisGlobal scaled generative AI inference on Amazon Bedrock

## テーマ

- Amazon Bedrockで繰り返し使うプロンプトをキャッシュし、医薬品有害事象報告の抽出処理を運用する事例。

## 著者の主張

- ArisGlobalは共有システム指示・抽出スキーマ・例示を先に配置し、その直後にcachePointを置き、案件固有の文書を後ろに配置した。CloudWatchでキャッシュ読み書きと入力トークンを監視する。記事によると、本番入力トークンの65%がキャッシュから供給され、月間推論費用は約40%減少した。

## 裏取り・注意点

- unverified。実用・再現性は独立に検証していない。費用と性能はArisGlobalがAWSに報告した値で、トラフィックやキャッシュ命中率に依存する。記事はClaude Sonnet 4.5の最小対象長を1,024トークンと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS公式ブログ、Shubham Gupta、Hitesh Sharma、Rakesh Kumar Sharma、Vibhu Pareek、2026年11月17日。https://aws.amazon.com/blogs/machine-learning/how-arisglobal-scaled-generative-ai-inference-on-amazon-bedrock/

## 変更履歴

- 2026-12-23: 初回登録
