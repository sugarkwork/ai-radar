---
name: "LossSlice: Shared-KV Transformerで文脈参照とトークン更新を分離する学習手法"
genre: "article"
url: "https://arxiv.org/abs/2612.46746"
published: "2026-12-29"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2138270129662366140"]
fetched_at: "2026-12-30T15:51:28.421632+00:00"
---

# LossSlice: Shared-KV Transformerで文脈参照とトークン更新を分離する学習手法

## テーマ

- LossSliceは、複数ターンのエージェント学習で短い回答・操作と長いツール出力が交互に現れる場合に、文脈を参照可能なまま、各層で更新する位置を減らす手法。Shared-KV Transformerでは上位層が下位層で計算されたKVを再利用できる性質を利用する。

## 著者の主張

- 論文では、教師あり位置から層ごとの依存関係を逆向きに追跡して必要な更新位置を特定し、残る処理をGPU間で分配すると説明している。Gemma-4-E4Bの3エポック微調整で検索タスク1.47倍、コーディング1.37倍、online GRPOのpolicy updateで1.20倍の高速化を報告。DeepSeek-V4.1-Flashでは1窓分の履歴再生により、32K LoRA更新で1.54倍を報告している。これらは論文著者による実験結果であり、一般環境での再現性や実用上の効果を独立に確認したものではない。

## 裏取り・注意点

- 論文本文は計算位置の依存追跡、exact slicing、bounded replay、GPU間のAll-to-All分配を説明し、モデル・タスク・GPU条件と比較結果を記載している。効果はモデル構造やローカル状態への依存、再生窓、教師あり位置の配置などの条件に左右される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v1）: https://arxiv.org/html/2612.46746v1

## 変更履歴

- 2026-12-30: 初回登録
