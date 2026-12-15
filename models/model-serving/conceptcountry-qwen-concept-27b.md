---
name: "Qwen Concept 27B"
genre: "model-serving"
url: "https://huggingface.co/ConceptCountry/qwen-concept-27b"
model: "ConceptCountry/qwen-concept-27b"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価値は作者の論文・モデルカードの報告であり、独立再現は未確認。作者の説明では評価値はbf16重みをQ8_0で提供した条件に基づき、量子化版ごとの効果は別途評価されていない。"
downloads: 100182
likes: 129
created: "2026-11-08"
updated: "2026-11-08"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120414479074673075"]
fetched_at: "2026-12-15T08:08:05.346594+00:00"
---

# Qwen Concept 27B

## 出来ること

- 作者のモデルカードは、Qwen3.8-27Bの9個のdown-projectionをweight-space programmingで編集した27Bパラメータモデルと説明している。作者の報告では、未編集モデルとの比較でGPQA Diamondが+4.3点、LiveCodeBench v6が+13.0点となり、thinking tokensをベンチマークにより27〜54%削減した。これらは作者の評価報告であり、独立検証済みの結果ではない。

## 目的・背景

- 作者の研究記事は、勾配計算やファインチューニングをせず、forward passで得た残差活性から方向を取り出し、交互に選んだ9層のdown-projectionへrank-one加算項として適用したと説明する。記事ではnorm-matched random editを対照として報告し、GPQA DiamondとLiveCodeBench v6では基準を満たした一方、IFBenchの対照条件は境界的として主張していない。

## 収録ファイル

- モデルカードにはbf16（約52 GB）、FP8_BLOCK（約30 GB）、NVFP4 W4A16（約20 GB）、GGUF Q8_0（約27 GB）、GGUF Q4_K_M（約16 GB）の形式が記載され、各形式フォルダーにSHA256SUMSがあるとされる。作者によれば評価値はbf16重みに基づき、量子化版は個別に評価されていない。

## 実行条件

- モデルカードには形式別のファイルサイズと形式に関する記載がある。NVFP4 W4A16はBlackwell-class hardware向けと説明される。GGUFの実行例はllama.cppを使用する。すべての形式で必要となる具体的なメモリ量、対応ソフトウェアの版、OS条件は確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の例では、llama.cppをインストールし、`llama serve -hf ConceptCountry/qwen-concept-27b:Q4_K_M`でローカルのOpenAI互換サーバーを起動する。作者はDocker Model Runnerで`docker model run hf.co/ConceptCountry/qwen-concept-27b:Q4_K_M`とする例も掲載している。

## 変更履歴

- 2026-12-15: 初回登録
