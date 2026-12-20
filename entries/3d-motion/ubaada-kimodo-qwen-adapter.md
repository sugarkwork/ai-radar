---
name: "Kimodo Qwen3-0.6B Text Encoder"
genre: "3d-motion"
url: "https://github.com/ubaada/kimodo-qwen-adapter"
repo: "ubaada/kimodo-qwen-adapter"
license: "unknown"
stars: 77
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
forks: 7
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 336
archived: false
flags: ["unverified"]
risk_notes: "README のVRAM、品質、対応キャラクターに関する数値や説明は作者の記載であり、独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/toyxyz3/status/2134665197428281597"]
fetched_at: "2026-12-20T19:35:32.809016+00:00"
---

# Kimodo Qwen3-0.6B Text Encoder

## 出来ること

- README によると、Qwen3-Embedding-0.6B を使ったテキストエンコーダーを Kimodo に組み込み、プロンプトからモーションを生成できる。生成したモーションを既存のリグ付き GLB キャラクターへ適用してアニメーション付き GLB を出力する手順と、キャラクターを付けずにモーションデータを取得する Python 例が示されている。VRAM削減やベンチマークの数値はREADME上の作者報告。

## 目的・背景

- NVIDIA Kimodo の Llama-3 8B テキストエンコーダーを、より小さい Qwen3-Embedding-0.6B ベースのアダプターに置き換えることを目的とする、とREADMEは説明している。

## 依存関係

- README のセットアップ例では、`requirements.txt`、`pygltflib`、`bitsandbytes`、および NVIDIA Kimodo リポジトリを pip で導入する。

## 実行条件

- README の例は CUDA デバイスを指定してモデルを読み込む。GLBアニメーション例にはスケルトンを持つ `.glb` キャラクターが必要と記載されている。その他の対応OSや詳細なハードウェア要件はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/ubaada/kimodo-qwen-adapter && cd kimodo-qwen-adapter` の後、`pip install -r requirements.txt pygltflib bitsandbytes git+https://github.com/nv-tlabs/kimodo.git` を実行する。次に `python kimodo_glb.py animate --glb my_character.glb --prompt "A person waves hello." --out waving.glb --quant q4` を実行して、リグ付きGLBをアニメーション化する。これはREADMEに記載された手順であり、実用性・再現性は未確認。

## 変更履歴

- 2026-12-20: 初回登録
