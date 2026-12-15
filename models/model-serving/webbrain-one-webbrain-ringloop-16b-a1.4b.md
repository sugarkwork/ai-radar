---
name: "WebBrain-RingLoop-16B-A1.4B"
genre: "model-serving"
url: "https://huggingface.co/webbrain-one/WebBrain-RingLoop-16B-A1.4B"
model: "webbrain-one/WebBrain-RingLoop-16B-A1.4B"
license: "mit"
flags: ["unverified"]
risk_notes: "性能・速度・VRAM値は配布者の報告であり、独立した再現・実機検証は未確認。BF16版はtrust_remote_code=Trueを要する。"
downloads: 1899
likes: 22
created: "2026-11-29"
updated: "2026-12-03"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2127337102337769939"]
fetched_at: "2026-12-15T08:09:28Z"
---

# WebBrain-RingLoop-16B-A1.4B

## 出来ること

- inclusionAI/Ring-mini-2.0の中間層を2回通すループ型のテキスト生成モデル。作者の技術レポートによると、層5〜14を2パスで実行し、1パス目の内部状態を2パス目へ渡す。追加学習した10.53Mパラメータ以外のベース重みは凍結したと説明されている。

## 目的・背景

- トークンごとの推論計算を増やし、長い思考トークンを出さない設定や短い思考制限の条件での性能向上を目指したモデル。作者は自前評価で、MATH-500のNo-CoTが20.0%から28.8%、MMLU-Pro STEMのNo-CoTが8.8%から39.6%になったと報告している。これは作者による評価結果で、独立検証済みの性能を意味しない。

## 収録ファイル

- 対象リポジトリはBF16版（約30.3 GiB）。作者は別リポジトリに、8GB VRAM向けPyTorch量子化版（NF3/INT8、7.01 GiB、バッチサイズ1のピーク7.31 GiB）およびllama.cpp用GGUF版（Q2_K/Q3_K_S/Q3_K_M/Q4_K_M）も案内している。これらは別配布物。対象リポジトリのライセンス表示はMIT。

## 実行条件

- 公式モデルカードはPyTorch/Transformersでtrust_remote_code=Trueを指定する例を掲載し、llama.cppでは専用対応を含むGGUF版を案内している。作者はQ3_K_S GGUFをRTX 5090で406 tok/sと報告している。BF16版や量子化版の実際の必要VRAMは、コンテキスト長や実行条件に依存し、ここでは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例はTransformersで次のようにロードする（モデルのカスタムコードを信頼して実行する設定を含む）。

```python
from transformers import pipeline
pipe = pipeline("text-generation", model="webbrain-one/WebBrain-RingLoop-16B-A1.4B", trust_remote_code=True)
messages = [{"role": "user", "content": "Who are you?"}]
pipe(messages)
```

同ページにはvLLMの起動例 `vllm serve "webbrain-one/WebBrain-RingLoop-16B-A1.4B"` もある。llama.cpp利用時は専用GGUF派生版を参照する。

## 変更履歴

- 2026-12-15: 初回登録
