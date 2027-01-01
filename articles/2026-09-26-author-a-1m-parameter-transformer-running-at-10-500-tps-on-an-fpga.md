---
name: "A 1M-parameter transformer running at 10,500 tps on an FPGA"
genre: "article"
url: "https://hyperbench.ai/blog/tiny-transformer-on-fpga/"
published: "2026-09-26"
flags: ["unverified"]
risk_notes: "速度、レイテンシ、資源使用率、およびHyperBenchによる修正効果は記事著者の報告。独立した再現・実用検証は未確認。記事では性能測定条件の一部（例: 10.5k decode tokens/sはモデル読み込みとプロンプト処理を除外）を明記している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2137692007204343888"]
fetched_at: "2027-01-01T09:04:52.740083+00:00"
---

# A 1M-parameter transformer running at 10,500 tps on an FPGA

## テーマ

- AMD Kria KV260 FPGA上で約93.5万パラメータのdecoder-only Transformerを実行し、重みとAttention KV cacheをオンチップメモリに収めてデコード速度を高めた実装と、HyperBenchを使ったHLS性能劣化の調査・修正についての技術記事。

## 著者の主張

- 著者によると、TinyBPEモデルの行列重みを4-bit量子化し、32重みごとにFP32スケールを用いて約0.59 MBに圧縮。重みと約1 MBのAttention cacheをFPGA内メモリに置き、行列積では動的量子化INT8活性値とQ4重みを使用し、他の主要処理はFP32で実装した。デコードループをFPGA内に移し、Attentionのキャッシュ走査を連続パイプライン化、行列エンジンを拡幅したと説明する。記事では、HBがループの初期化・リダクション配置を修正した後、行列関数のHLS上限が20,310から899 cyclesへ低下し、推定クロック周期が4.4 nsになったと報告。最終デザインは約10.5k decode tokens/s（モデル読み込み・プロンプト処理を除外）と報告されている。

## 裏取り・注意点

- 具体的な構成と手順は記事本文に記載されているため、記事を技術情報の一次出典として採用。性能値、HLS結果、HyperBenchの検出・修正効果はいずれも著者の記載であり、独立実測ではない。記事中ではHLSスケジュール結果と実機ボードのスループット測定を区別している。利用者が同じ結果を再現できるかは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hyperbench, “A 1M-parameter transformer running at 10,500 tps on an FPGA” (2026-09-26): https://hyperbench.ai/blog/tiny-transformer-on-fpga/

## 変更履歴

- 2027-01-01: 初回登録
