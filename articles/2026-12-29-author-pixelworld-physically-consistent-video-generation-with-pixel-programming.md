---
name: "PixelWorld: Physically Consistent Video Generation with Pixel Programming"
genre: "eval"
url: "https://arxiv.org/abs/2612.47147"
published: "2026-12-29"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/OLDPANN/status/2138194280904815093"]
fetched_at: "2026-12-30T18:20:49.300504+00:00"
---

# PixelWorld: Physically Consistent Video Generation with Pixel Programming

## テーマ

- LLMにPythonコードを書かせ、外部の物理エンジン、3Dレンダラー、拡散モデルを使わずに、シーンの動きの計算とRGBフレーム出力を行う「pixel programming」を提案・評価する論文。

## 著者の主張

- 著者らは、PixelWorldが9つのベンチマークで評価され、GPT-6.3-Astraが主要指標で比較対象を上回ったと報告している。物理動画の4指標ではPhysics-IQ 60.46、Last Exam 73.54、PhyGenBench 0.833、PCVE 0.788を掲載。同一モデルを使った比較でも、pixel programmingがBlender単体およびBlenderと動画拡散を組み合わせた構成を上回ったと述べる。これらは論文内の評価結果と著者の解釈であり、独立した再現確認を示すものではない。

## 裏取り・注意点

- 論文本文の手順では、タスク入力（指示、任意の視覚入力、出力仕様）を受けてLLMがPythonプログラムを作成し、実行結果やログを確認しながら編集・再実行する。出力仕様は解像度、フレーム数、フレームレートを含み、提出時の検査は形式、該当する場合の初期フレーム整合性、作業環境の規則遵守を確認すると説明されている。既定評価条件として720p・24 FPSなども記載。ベンチマーク数値、費用比較、他方式との優劣は論文著者の報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文（本文・評価表・手順）：https://arxiv.org/abs/2612.47147

## 変更履歴

- 2026-12-30: 初回登録
