---
name: "Hyperflare MoE Offload Predictors"
genre: "model-serving"
url: "https://huggingface.co/local-inference-lab/hyperflare-offload-predictors"
model: "local-inference-lab/hyperflare-offload-predictors"
license: "apache-2.0"
downloads: 0
likes: 4
created: "2026-12-03"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "性能値と完全常駐実行との数値的同等性は配布者の記載であり、独立した再現確認はしていない。対応条件は対象モデル・GPU世代・量子化形式ごとに限定される。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2128959779603398739"]
fetched_at: "2026-12-15T07:56:48Z"
---

# Hyperflare MoE Offload Predictors

## 出来ること

- VRAM・ホストRAM・NVMeの3階層でMoEモデルの重みをオフロードするHyperflare向けに、将来のエキスパートを予測して先読みする学習済み予測器と、層ごとの非均一なknapsack分割データを提供する。モデルカード記載のheld-out autoregressive decode評価では、Qwen3.8のTop-16 RecallはDMA先読みで直接投影の0.6741に対し学習済み予測器0.9153、NVMe先読みで0.6029に対し0.8811。これは配布者が掲載した評価値で、実運用での速度向上を示す独立測定ではない。

## 目的・背景

- エキスパートの選択後にRAMやNVMeから重みを転送する待ち時間を減らす目的で、予測器が後続層のエキスパートを推定して転送を先行させる。モデルカードによれば先読みは助言的で、予測精度にかかわらずルーター出力とエキスパート演算を変更しない。

## 収録ファイル

- モデルカードによれば、モデル別ディレクトリに予測器重みmodel.safetensors、knapsack.safetensors、config.json、knapsack_profile.json、metrics.jsonを収録。各ファイルの用途と形式はモデルカードのRepository Layout欄に記載されている。

## 実行条件

- モデルカード記載の条件は、GLM-5.3およびQwen3.8が単一GPU（TP=1）のSM120/SM121 NVFP4 exportかつ--no-mixed-prefill、DeepSeek-V4.1がTP=2のSM120/SM121 MXFP4（w4a8_mx repacked）export。チェックポイントは対象モデルのrouter weightsとhidden-state geometryに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例（DeepSeek-V4.1-Flash TP2）：まず `hf download local-inference-lab/hyperflare-offload-predictors --include "deepseek41/*" --local-dir ./predictors` で取得し、学習済み予測器を使う場合は `ignition export deepseek-v4.1-flash --gpus 0,1 --tiered-moe-offload --offload-predictor learned --offload-predictor-weights ./predictors/deepseek41/model.safetensors` を実行する。需要時ロードとknapsack分割のみを使う例は、`--offload-predictor none` と `./predictors/deepseek41/knapsack.safetensors` を指定する。モデルカードでは `--offload-predictor auto` が対応recipeの予測器を自動取得すると説明している。

## 変更履歴

- 2026-12-15: 初回登録
