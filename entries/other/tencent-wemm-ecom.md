---
name: "WeMM-Ecom"
genre: "other"
url: "https://github.com/Tencent/WeMM-Ecom"
repo: "Tencent/WeMM-Ecom"
license: "unknown"
language: "Shell"
archived: false
flags: ["unverified"]
risk_notes: "READMEはコードをApache License 2.0とし、モデル重みは各Hugging FaceリポジトリのLICENSEに従うとしている。重みごとの利用条件はこのREADMEだけでは確認できない。日本語対応と具体的なハードウェア要件はREADMEに記載がない。ベンチマーク値はREADME記載の開発者報告で、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
stars: 101
forks: 2
open_issues: 1
size_kb: 3826
created: "2026-11-18"
updated: "2026-12-01"
commits_30d: 1
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2125945172420968759"]
fetched_at: "2026-12-31T07:59:01.705631+00:00"
---

# WeMM-Ecom

## 出来ること

- READMEによると、WeMM-Ecomは商品理解、マルチモーダル検索、コンプライアンス監査、ライブ配信コマースなどを対象とする視覚・言語モデル群。画像を入力する推論例があり、InstructモードとThinkingモードを利用できると説明されている。

## 目的・背景

- WeChat Visionが開発した、中国語・英語対応のマルチモーダル基盤モデルとして説明されている。0.8B、2B、4B、9Bのdenseモデルと、35B-A3B（3B active parameters）のMoEモデルを掲載。README記載のベンチマーク値は開発者による報告であり、独立に検証された結果ではない。

## 依存関係

- Transformersでの例では、README記載の依存条件は `transformers>=5.3.0`。実行例は `pip install -r requirements.txt` を案内している。vLLM、SGLang、llama.cpp向けの案内もある。

## 実行条件

- READMEはBF16、FP8、GPTQ、GGUFの重みを掲載し、Transformers、vLLM、SGLang、llama.cppでの利用を案内している。具体的なGPU・メモリ要件はこのREADMEに記載がない。

対応言語: READMEはモデル群を中国語・英語対応と説明。（出典: https://github.com/Tencent/WeMM-Ecom）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのTransformers例: `pip install -r requirements.txt` を実行し、`python examples/transformers_inference.py --model tencent/WeMM-Ecom-2B --image assets/examples/product_0.jpg --prompt "Describe this product."` のようにモデルと画像、プロンプトを指定する。Instructモードには `--no-thinking` を指定する。

## 変更履歴

- 2026-12-31: 初回登録
