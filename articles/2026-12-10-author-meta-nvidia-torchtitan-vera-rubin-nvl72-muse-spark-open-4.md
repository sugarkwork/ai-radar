---
name: "MetaとNVIDIA、TorchTitanでVera Rubin NVL72上のMuse Spark Open事前学習ワークロードを4倍高速化"
genre: "article"
url: "https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "4倍という性能値は記事の著者らによる、早期アクセス環境での短時間ベンチマーク報告であり、独立実測ではない。測定条件には、最適化後のforce-balanced expert routingと初期ベースラインのlearned routingの違いが含まれる。記事記載のレシピはTorchTitanのドラフトPRに追加されたものとして説明されており、実用環境での再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NVIDIAAIInfra/status/2131075612865671273"]
fetched_at: "2026-12-27T23:49:11.334290+00:00"
---

# MetaとNVIDIA、TorchTitanでVera Rubin NVL72上のMuse Spark Open事前学習ワークロードを4倍高速化

## テーマ

- Muse Spark Openの事前学習をモデルにしたワークロードを、TorchTitanでNVIDIA Vera Rubin NVL72上に実行するための最適化とベンチマーク。

## 著者の主張

- 著者らは、単一NVL72ラックの64 GPU、シーケンス長32K、約210万トークン/stepの短時間ベンチマークで、初期GB300 NVL72ベースラインに対してMXFP8でGPUあたり最大4倍、BF16で約3倍の学習スループットを報告している。内訳として、GB300上でTorchTitanを共同最適化して2倍、Vera Rubinへの移行でさらに2倍と説明。FSDP2・context parallelism・expert parallelismの組合せ、Dist-MoE、activation/optimizer-state offloading、FlashAttention 4、MXFP8を挙げ、64 GPU向けの2種類のレシピ名とtorchrun起動例、依存関係の版・コミットを掲載している。

## 裏取り・注意点

- 4倍などの性能値は記事の著者らによる早期アクセス機材での測定報告。最適化後の実行はforce-balanced expert routing、初期ベースラインはlearned routingと記載されており、比較条件に差がある。記事はベンチマークを短時間のsteady-state測定と説明し、結果をearly resultsとしている。レシピはTorchTitanのドラフトPR #6346に追加されたものとして示されている。この記事に記載された条件や手順の実環境での再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [PyTorch公式記事](https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan/)

## 変更履歴

- 2026-12-27: 初回登録
