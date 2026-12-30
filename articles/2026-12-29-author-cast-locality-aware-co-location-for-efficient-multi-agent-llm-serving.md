---
name: "Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving"
genre: "model-serving"
url: "https://arxiv.org/abs/2612.46239"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "論文段階の著者報告であり、独立した再現確認は未実施。実用環境での効果や再現性は未確認。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/OLDPANN/status/2138306427760640254"]
fetched_at: "2026-12-30T18:02:41.953559+00:00"
---

# Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving

## テーマ

- 複数のLLMエージェントをデータ並列サービングの各インスタンスへどう配置するかを扱う。エージェント間のKVキャッシュ保持・再利用、キャッシュミスによるprefillとdecodeの干渉、MoEモデルのexpert重み読み込みをまとめて考慮する。

## 著者の主張

- 著者らはCastを、エージェントごとの呼び出し率・入出力長・prefix再利用機会・expert選択などのプロファイルとハードウェア特性から、候補配置のprefix保持、missed-prefill需要、共有step timeを推定する仕組みとして説明している。DP Router、Runtime Monitor、Prefix Cache Garbage Collectorで配置・ルーティング・更新を管理する。論文の評価では、Qwen3-30B-A3Bを用い、4×RTX A6000のDP2構成でAgentix比の平均呼び出し遅延11–44%、P99遅延29–64%、平均ジョブ完了時間11–42%減、4×RTX PRO 6000のDP4構成ではそれぞれ1–23%、2–33%、1–19%減と報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- 論文本文はAutoGenの4ワークフロー（SWE-bench、AppWorld、GDPval、GAIA）の記録トレースを再生して評価したと説明し、DP2/DP4のGPU構成とQwen3-30B-A3Bを明記している。高負荷でシステムが飽和すると、長い再利用距離のprefixを保持できず、配置分離による追加効果が縮むという制限も記載されている。評価は論文内の実験報告であり、独立した再現・実運用での有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文概要・著者・提出日：[arXiv abstract](https://arxiv.org/abs/2612.46239)。手法、実装構成、評価条件、結果、制限：[論文本文](https://arxiv.org/html/2612.46239v1)。

## 変更履歴

- 2026-12-30: 初回登録
