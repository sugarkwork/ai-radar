---
name: "Aurora-R1"
genre: "finance-quant"
url: "https://huggingface.co/austin-starks/Aurora-R1"
model: "austin-starks/Aurora-R1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能値はモデル作者が公開したオフライン評価の報告で、独立した実測ではない。カード自身が平均リターン・アルファはマイナスと記載しており、実運用の収益性を示すものではない。"
downloads: 736
likes: 58
created: "2026-12-08"
updated: "2026-12-13"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132373286671532538"]
fetched_at: "2026-12-26T20:28:35Z"
---

# Aurora-R1

## 出来ること

- 作者の説明では、thinkingmachines/Inkling-2-MiniをベースにしたLoRAアダプタで、取引エージェントの計画JSON生成、ツール呼び出し、Python取引戦略の作成を行う。Hugging FaceのモデルカードはPEFTを使った読み込み例を掲載している。

## 目的・背景

- 作者はWhite Circle Halo Competitionのft-inklingトラック向けに作成したモデルと説明している。モデルカードには、教師ありファインチューニング後にOffline GRPOを複数回行ったとの記載がある。

## 収録ファイル

- モデル配布ページにはLoRAアダプタのsafetensorsファイルとadapter_config.jsonが掲載されている。

## 実行条件

- モデルカードの例では、TransformersとPEFTを使ってベースモデルthinkingmachines/Inkling-2-Miniを読み込み、Aurora-R1アダプタを適用する。評価用スクリプトの依存関係やGPUを使う評価例もカードに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuickstartに、AutoTokenizerとAutoModelForCausalLMでベースモデルを読み込み、PeftModel.from_pretrainedでAurora-R1を適用するPython例がある。完全なベンチマーク再現手順もモデルカードから参照できる。

## 変更履歴

- 2026-12-26: 初回登録
