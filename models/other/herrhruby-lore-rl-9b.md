---
name: "LOrE-RL-9B"
genre: "other"
url: "https://huggingface.co/HerrHruby/LOrE-RL-9B"
model: "HerrHruby/LOrE-RL-9B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードのハーネス例は指揮役・実行役にGPUを4枚ずつ割り当てる構成で、GPU 1枚での逐次実行条件は確認できない。ベンチマークや100万超トークンでの性能向上は著者側の評価報告で、独立実測ではない。"
downloads: 138
likes: 1
created: "2026-09-25"
updated: "2026-12-10"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131364374346715636"]
fetched_at: "2026-12-27T17:32:29Z"
---

# LOrE-RL-9B

## 出来ること

- LOrEハーネス内で、問題に対する探索方向を提案する指揮役として動作し、実行役が各方向を調べて返す要約をもとに最終回答を生成する。モデルカードでは、実行役に凍結されたLOrE-MidT-9Bを使う構成を案内している。

## 目的・背景

- 著者サイトは、誤答したQwen3.5-9BのTCSBench推論ログで、新しい方向に割かれる推論の割合がトレース序盤の58%から終盤には5%未満になると報告し、この現象を探索の収縮と呼ぶ。LOrEは指揮役と実行役を分け、方向と短い要約を次のターンへ渡す設計。著者サイトは研究系ベンチマークでの改善と100万超の生成トークンまでの性能向上を報告している。

## 収録ファイル

- Hugging FaceモデルカードではSafetensors形式の9Bパラメータモデルとして掲載。型はBF16。特別トークンとして `<direction>`、`</direction>`、`<summary>`、`</summary>` が説明されている。

## 実行条件

- モデルカードはTransformersおよびvLLMでのロードに言及する。LOrEハーネスの利用例は指揮役と実行役を組み合わせ、text-only実行を指定する。例では8 GPUを指揮役・実行役に4枚ずつ割り当てている。必要VRAMやGPU 1枚での逐次実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式コードリポジトリの `inference/` にあるハーネスと実行手順を参照する。モデルカード例では `python -m inference.lore.run_dual` を使い、`--mr-model HerrHruby/LOrE-RL-9B`、`--e-model HerrHruby/LOrE-MidT-9B`、`--language-model-only`、`--max-layers 12`、`--max-directions-per-layer 5` などを指定する。例のGPU割当は指揮役0–3、実行役4–7。

## 変更履歴

- 2026-12-27: 初回登録
