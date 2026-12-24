---
name: "AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning"
genre: "article"
url: "https://arxiv.org/html/2612.31345v1"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "手順の実用性・再現性は独立に確認されていない。論文の記述に基づく内容であり、性能値や実機結果も著者らの報告である。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/itarutomy/status/2135880635839328566"]
fetched_at: "2026-12-24T01:15:04.052612+00:00"
---

# AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

## テーマ

- 画像言語モデルをロボット操作エージェントへ訓練するAuroRUAと、失敗した試行の原因ターンから反省文付きで再試行するReflective Fine-Tuning（ReF²T）の手法を扱う論文。

## 著者の主張

- 著者らは、シミュレータの状態・時系列フレーム・エージェントの行動履歴を監査役が照合して失敗ターンと反省文を作り、その状態から各失敗を3回再試行し、成功した軌跡を反省文なしで訓練に使う手順を提示している。論文では、LIBERO-PROで80.9%、ManiSkill3で53.8%の成功率を報告。実機評価はAgileX Piperの単腕5タスク各5試行で17/25、両腕2タスク各10試行で双方70%と報告している。これらは論文著者の実験結果であり、独立実測ではない。

## 裏取り・注意点

- 論文本文には手法の流れ、データ規模、訓練設定、評価条件が記載されている。訓練にはLIBERO由来の610タスクと約2,800軌跡を使い、失敗再試行から約2,300件の成功軌跡を得たと著者らは記述。ReF²Tはシミュレータ状態の保存・復元と内部状態を使うため、論文自身が実機へ直接適用する難しさを限界として挙げている。手順の実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らの論文本文（arXiv:2612.31345v1）。

## 変更履歴

- 2026-12-24: 初回登録
