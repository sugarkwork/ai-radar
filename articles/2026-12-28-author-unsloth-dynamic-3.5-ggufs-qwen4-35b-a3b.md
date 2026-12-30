---
name: "Unsloth Dynamic 3.5 GGUFs：Qwen4-35B-A3Bの量子化とベンチマーク"
genre: "article"
url: "https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/support_huihui/status/2138100717143605292"]
fetched_at: "2026-12-30T08:48:14.213556+00:00"
---

# Unsloth Dynamic 3.5 GGUFs：Qwen4-35B-A3Bの量子化とベンチマーク

## テーマ

- Unsloth Dynamic v3.5（UD3.5）で量子化したQwen4-35B-A3B向けGGUFの紹介と、エージェント系・推論・コード関連ベンチマークの評価条件および結果を解説する公式記事。

## 著者の主張

- Unslothは、UD3.5がTerminal Bench 4.1などで他の量子化モデルより高い性能を示し、元のFP8モデルに近いタスク性能を回復すると主張している。また、RTX 5090上のUnsloth DesktopではUD-Q4_K_XLで最大450 tokens/sに達すると記載。これらは記事著者の報告であり、独立実測ではない。

## 裏取り・注意点

- 記事にはTerminal Bench 4.1（最大500ステップ、最大8時間、1M context）、Terminal Bench 2.1およびDeepSWE（512K context）などの条件、量子化別の集計表、評価中に判明したgrader・環境上の問題と修正内容が記載されている。記事自身が推論速度や時間制限によってベンチマークスコアが変わると説明し、一部タスクの除外や再採点も報告している。結果の一般化や再現性はこの資料だけでは独立確認していない。実機でのモデル動作確認も行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Unsloth Dynamic 3.5 GGUFs（Unsloth公式ドキュメント）](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs)

## 変更履歴

- 2026-12-30: 初回登録
