---
name: "Maincode Matilda Quokka 1 40B"
genre: "other"
url: "https://huggingface.co/Maincode/Matilda-Quokka-1-40B"
model: "Maincode/Matilda-Quokka-1-40B"
license: "apache-2.0"
downloads: 2694
likes: 408
created: "2026-12-14"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "Transformersではtrust_remote_code=Trueを指定し、リポジトリ内のモデルコードを読み込む。BF16重みは約79.2 GBで、実行時には追加メモリが必要。vLLM・SGLang・llama.cppは専用サポートが必要で、標準ビルドでは読み込めない。設定上のコンテキスト長は262,144トークンだが、作者はその全長で品質を評価していない。ベンチマーク値と学習計算量は作者の報告で、独立評価ではない。"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/lxd87257936/status/2134543321246658745"]
fetched_at: "2026-12-21T04:11:55Z"
---

# Maincode Matilda Quokka 1 40B

## 出来ること

- テキストと画像を入力し、テキストを出力する推論モデル。言語モデル部分は39.1Bパラメータ、画像エンコーダーは0.46Bパラメータ。作者はツール呼び出しや複数段階のコーディングタスクにも対応すると説明している。動画入力には対応しない。

## 目的・背景

- 作者の説明によると、2つの公開27Bモデルの学習済み層を前半・後半に分けて接続し、新しいRelay層を加えるRetrofit Transformer方式で構成。基盤モデル段階はAMD Instinct MI355Xで約8,800 GPU時間と報告されている。

## 収録ファイル

- 公式リポジトリにはモデル重み、設定、tokenizer、画像processor、README、Apache 2.0のLICENSEおよびNOTICEがある。重みはBF16で約79.2 GB（言語モデル約78.3 GB、画像塔約0.9 GB）。

## 実行条件

- 公式モデルカードはTransformers 5.2.0以降を案内し、tokenizerとmodelの読み込みにtrust_remote_code=Trueを指定する。BF16重みは約79.2 GBで、実行時メモリが別途必要。vLLM、SGLang、llama.cppには専用サポートが必要で、標準ビルドでは読み込めないと作者が記載。

対応言語: 不明。確認した公式モデルカードと作者の技術記事では、入力・出力に使える自然言語の対応範囲を明示していない。（出典: https://huggingface.co/Maincode/Matilda-Quokka-1-40B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersでの基本例：
```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "Maincode/Matilda-Quokka-1-40B"
tokenizer = AutoTokenizer.from_pretrained(model_id, trust_remote_code=True)
model = AutoModelForCausalLM.from_pretrained(
    model_id, trust_remote_code=True, dtype="bfloat16", device_map="auto"
)
messages = [{"role": "user", "content": "Write a Python function that checks whether a number is prime."}]
inputs = tokenizer.apply_chat_template(
    messages, add_generation_prompt=True, return_tensors="pt", return_dict=True
).to(model.device)
output = model.generate(**inputs, max_new_tokens=4096, do_sample=True,
                        temperature=1.0, top_p=0.95, top_k=20)
print(tokenizer.decode(output[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```
画像入力にはAutoModelForImageTextToTextとAutoProcessorを使う。詳細な画像入力例とサービング手順は公式モデルカードを参照。

## 変更履歴

- 2026-12-21: 初回登録
