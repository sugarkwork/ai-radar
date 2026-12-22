---
name: "RCO: Riemannian Constrained Optimization"
genre: "other"
url: "https://github.com/IST-DASLab/RCO"
flags: ["unverified"]
risk_notes: "性能比較（進化的探索より3〜16倍低い実行時間など）はREADMEが論文の報告として記載した主張で、独立実測ではありません。"
repo: "IST-DASLab/RCO"
stars: 117
forks: 15
open_issues: 0
size_kb: 86
language: "Python"
created: "2026-05-16"
updated: "2026-06-13"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122239010013655240"]
fetched_at: "2026-12-21T18:19:50.842876+00:00"
---

# RCO: Riemannian Constrained Optimization

## 出来ること

- 予算制約付きの離散割当を、Riemannian Constrained Optimization（RCO）で探索するリファレンス実装です。READMEは、混合精度量子化（線形層に2〜8 bitを割り当て）とMoE専門家の枝刈りに適用するパイプラインを説明しています。処理段階は、GPTQデータベース作成、RCO探索、Hugging Faceチェックポイントの生成です。

## 目的・背景

- READMEによると、グループをまたぐ目的関数では、グループごとの代理目的だけを最適化する動的計画法では真の目的を直接最適化できず、ペナルティ法やラグランジュ緩和では予算制約を近似的にしか満たせない場合があります。RCOは予算制約面への接空間射影、再traction、ベクトル輸送をAdamに組み合わせ、離散割当にGumbel-STEと予算制約付きDPソルバーを使うと説明されています。

## 依存関係

- READMEには `pip install -r requirements.txt` のセットアップ手順があります。個々の依存パッケージやバージョンは、今回提供されたREADME本文では確認できません。

## 実行条件

- READMEは、リポジトリのルートからトップレベルのPythonスクリプトを直接実行でき、各スクリプトが `src/` を `sys.path` に追加すると説明しています。量子化データベース作成例は `torchrun --nproc-per-node=8` を使います。必要なハードウェア、Python・ライブラリのバージョンなどは、提供された本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `pip install -r requirements.txt` を実行し、その後リポジトリのルートで `torchrun --nproc-per-node=8 run_quantize.py --model_name_or_path Qwen/Qwen3-8B --quantizable_modules '.*(q|k|v|o|gate|up|down)_proj$' --pre_block_modules model.embed_tokens --block_modules model.layers --post_block_modules model.norm lm_head --calibration_data fineweb_edu --bitwidth_options 2 3 4 5 6 7 8 --calibration_bitwidth 4 --group_size 128 --save_dir $RCO_DATA_ROOT/qwen3_8b_db` を実行して量子化データベースを作成します。READMEには `scripts/run_quantize.sh Qwen/Qwen3-8B $RCO_DATA_ROOT/qwen3_8b_db 8` のラッパー例もあります。後続の探索・チェックポイント生成は `rco_search_quant.py` または `rco_search_prune.py`、続いて `run_build_checkpoint.py` を使うと記載されています。

## 変更履歴

- 2026-12-22: 初回登録
