---
name: "DeepSeek-V4.1-Flash on Vera Rubin NVL72: 58x Throughput vs. GB300 NVL72 at 387 tokens/s"
genre: "article"
url: "https://vllm.ai/blog/2026-11-12-deepseek-v41-flash-vera-rubin"
published: "2026-11-12"
flags: ["unverified"]
risk_notes: "ベンチマーク値と最適化効果はInferact/vLLM著者らの報告であり、独立検証は未確認。記事の説明はVera Rubin NVL72上の特定構成に関するもので、MooncakeのHBMプールは著者らも実験的と記している。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/NFT_Chen/status/2121022568408944815"]
fetched_at: "2026-12-08T19:40:58.303414+00:00"
---

# DeepSeek-V4.1-Flash on Vera Rubin NVL72: 58x Throughput vs. GB300 NVL72 at 387 tokens/s

## テーマ

- Vera Rubin NVL72上でDeepSeek-V4.1-FlashをvLLMで提供するための最適化を解説する技術記事。対象は大規模なラック構成とSemiAnalysis AgentXのエージェント型サービング負荷。

## 著者の主張

- InferactとvLLMチームは、AgentXで1 GPUあたり最大2.52M tokens/s、387 tokens/s/user時に1.7M tokens/s/GPU、単一同時セッションで1,810 tokens/sを報告し、後者の条件ではGB300 NVL72比58倍と述べる。手法としてRubinのメモリ領域とSM107向けカーネル改修、低遅延TP8デコード、Mooncakeのラック共有KVプール、EngramテーブルのGPU間共有、Dynamoの負荷認識ルーティングを説明する。ベンチマーク測定には実際の重みとAgentXトークンを用いた`vllm bench forward`等を使用したと記載。これらの数値と効果は記事著者の報告。

## 裏取り・注意点

- 記事は2026-11-12公開。記載の実装・性能はVera Rubin NVL72を用いた著者チームの構成と測定条件に依存し、独立した再現確認はしていない。著者はHBMプールを実験的と明記している。一般的な導入手順やコマンド一式を示す記事ではなく、最適化の仕組みと測定方法を詳述する技術解説。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- vLLM公式ブログ「DeepSeek-V4.1-Flash on Vera Rubin NVL72: 58x Throughput vs. GB300 NVL72 at 387 tokens/s」https://vllm.ai/blog/2026-11-12-deepseek-v41-flash-vera-rubin

## 変更履歴

- 2026-12-08: 初回登録
