---
name: "LLaMA-Mesh"
genre: "3d-motion"
url: "https://github.com/nv-tlabs/LLaMA-Mesh"
repo: "nv-tlabs/LLaMA-Mesh"
license: "unknown"
stars: 1187
forks: 74
open_issues: 25
size_kb: 138
language: "Python"
created: "2024-11-14"
updated: "2025-03-28"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135654146523214228"]
fetched_at: "2026-12-23T19:55:51.471727+00:00"
---

# LLaMA-Mesh

## 出来ること

- 公式READMEによると、頂点座標と面の定義をプレーンテキストで表し、テキストからの3Dメッシュ生成、文章とメッシュを混在させた出力、入力メッシュの理解を一つのモデルで扱います。モデル重みとオンラインデモへのリンクもREADMEにあります。

## 目的・背景

- 論文概要では、テキストで事前学習されたLLMが持つ空間知識を活用し、会話による3D生成とメッシュ理解を可能にする狙いが説明されています。メッシュをプレーンテキストで表すことで、語彙を拡張せずLLMに取り込む方法を採用しています。

## 依存関係

- READMEには依存関係の一覧やバージョン指定はありません。Transformersを使う推論例は掲載されています。

## 実行条件

- READMEに示されたTransformersの例では、Python環境で`transformers`の`AutoModelForCausalLM`と`AutoTokenizer`を使い、`Zhengyi/LLaMA-Mesh`からモデルとトークナイザーを読み込みます。必要なハードウェア、ライブラリのバージョン、ライセンス条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gradio UIを起動する手順として、リポジトリのREADMEは`python app.py`を示しています。Transformersを使う場合は次のコードでモデルとトークナイザーを読み込みます。
```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_path = "Zhengyi/LLaMA-Mesh"
tokenizer = AutoTokenizer.from_pretrained(model_path)
model = AutoModelForCausalLM.from_pretrained(model_path, device_map="auto")
```
READMEはGradio UIを推論結果の可視化に推奨しています。

## 変更履歴

- 2026-12-23: 初回登録
