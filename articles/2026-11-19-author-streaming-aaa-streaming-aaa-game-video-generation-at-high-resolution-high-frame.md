---
name: "Streaming-AAA: Streaming AAA Game Video Generation at High Resolution, High Frame Rate, and Low Latency"
genre: "article"
url: "https://arxiv.org/abs/2611.26040"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "43 FPSと約198 msは著者らの報告値。論文では198 msをネットワーク伝送とコーデックのオーバーヘッドを除く理論上の計算レイテンシとして算出しており、実プレイ時の総遅延を示す値ではない。評価対象は主に単一ゲームタイトルのデータで、未知のゲームへの一般化には限界があると著者らは記している。独立した再現・実機検証は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124495617833701872"]
fetched_at: "2026-12-27T02:44:26.238070+00:00"
---

# Streaming-AAA: Streaming AAA Game Video Generation at High Resolution, High Frame Rate, and Low Latency

## テーマ

- 操作入力に応じてゲーム映像をストリーミング生成するStreaming-AAAの研究論文。著者らは、NVIDIA A800 GPU上で1080p・43 FPSの生成を報告している。

## 著者の主張

- 設計の要点として、高解像度デコード向けに再設計したVAE、長期依存を扱うためのdiffusion forcingによる事前学習、推論効率を高める蒸留とメモリ圧縮を説明している。拡散モデルとVAEデコーダを別GPUに配置してパイプライン実行し、2段階のデノイズを用いる構成も記載。著者らは、Genshin Impactを対象にした実験と1時間の連続生成ストレステストを報告している。

## 裏取り・注意点

- 論文のレイテンシ分析では、拡散モデル93 ms、VAEデコーダ58 msに、操作が処理途中に届く場合を考慮した拡散処理の半ステップ分を加え、約198 msとしている。これはネットワーク伝送とコーデックのオーバーヘッドを含まない理論上の計算レイテンシ。FPSとレイテンシは論文記載の著者報告であり、独立測定ではない。著者ら自身が、単一ゲーム由来のデータに基づくため、未知の環境・画風・ゲームメカニクスへの一般化は限定的と述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・公開日：[arXiv:2611.26040](https://arxiv.org/abs/2611.26040) / [HTML版](https://arxiv.org/html/2611.26040v2)

## 変更履歴

- 2026-12-27: 初回登録
