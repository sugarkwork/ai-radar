---
name: "Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend"
genre: "model-serving"
url: "https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash"
published: "2026-12-14"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2136322539567874177"]
fetched_at: "2026-12-25T06:14:21.540387+00:00"
---

# Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend

## テーマ

- DeepSeek-V4.1-FlashをAtlas 950 SuperPoDの64 NPUで配信する際のデコード性能と最適化。DP64・EP64・TP1構成、注意機構のメタデータ共有、NUMA単位のCPU固定、細粒度TP、W4A4 MegaMoEの処理経路を解説する。

## 著者の主張

- Ascend Teamは128K入力・1K出力の定常状態で、NPU当たり同時要求256時に11,062.70 tok/s/NPU、同時要求8時に換算319.88 tok/s/userを報告。EP8からEP64で3,409.63から6,604.65 tok/s/NPUへ増加したという。EP16からEP64のHBM常駐条件では39.4%増、平均ステップ時間が5.66 ms短縮し、その約95%をMegaMoE時間の減少が占めると説明する。同一バッチサイズのW4A8比較ではW4A4 MegaMoEが1.065～1.276倍と報告。

## 裏取り・注意点

- 公式記事の測定表と本文を確認。128KはMock KVを使用した論理入力長131,072、出力1,024。DSparkは3トークンを提案し、受理長3.25は合成値。EP拡張比較では強制均等ルーティングを使用し、EP8のみEngramをCPUにオフロードしている。DeepInferの約9,940 tok/s/NPUは公式グラフから読み取った概算。ユーザー速度はNPU当たりスループットをバッチサイズで割った換算値。記事はメタデータのバッチ化、NUMAローカルCPUプール、All-to-AllとReduce-Scatter、FP4再量子化、URMA直接書き込みを説明する。独立実測は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- vLLM Blog、The Ascend Team on vLLM、2026-12-14。https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash

## 変更履歴

- 2026-12-25: 初回登録
