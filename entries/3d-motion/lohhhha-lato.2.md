---
name: "LATO.2"
genre: "3d-motion"
url: "https://github.com/LoHhhha/LATO.2"
repo: "LoHhhha/LATO.2"
license: "MIT"
stars: 598
language: "Python"
created: "2026-07-12"
updated: "2026-11-22"
forks: 41
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 51338
archived: false
flags: ["unverified"]
risk_notes: "READMEは生成メッシュに穴や誤った接続が残る場合があると記載し、スケール拡大で大部分を解消できると著者らは考えていると説明しています。処理時間・VRAMの記載はH800での著者報告で、独立実測ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124004880759087589"]
fetched_at: "2026-12-26T08:40:44.091241+00:00"
---

# LATO.2

## 出来ること

- V-Flowで指定した数の頂点位置を生成し、T-Flowでその頂点の接続を予測するメッシュ生成手法です。READMEでは、パーツ単位の生成とトポロジー適応編集を挙げています。画像入力ではTRELLISの疎構造ステージで粗いボクセル足場を作り、V-Flow、T-Flowの順に処理します。画像からの実行例は `python scripts/image_e2e_inference.py --image_dir <dir> --out_dir <dir> --vert_num 2000`。メッシュ入力では `python scripts/e2e_inference.py --mesh_dir <dir> --out_dir <dir> --vert_num 2000`。

## 目的・背景

- 頂点位置の生成とメッシュ接続の予測を分離し、生成時の頂点数を制御できるようにする研究プロジェクトです。

## 依存関係

- README記載のセットアップはPython 3.10、PyTorch 2.6.0、CUDA 12.4のconda環境を作成し、CUDA拡張のビルドにCUDA Toolkitの `nvcc` を必要とします。画像入力パイプラインはTRELLISの疎構造ステージとBiRefNetによる前景抽出を利用します。

## 実行条件

- READMEは約8 GBのVRAMで動作し、H800 1基でメッシュあたり約5秒と報告しています。これはREADMEに記載された著者側の環境・報告値です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/LoHhhha/LATO.2.git`、`cd LATO.2`、`. ./setup.sh --all`。続いて `python scripts/ckpt_download.py` でHugging Face Hubから重みを `ckpt/` に取得し、推論スクリプトを実行します。

## 変更履歴

- 2026-12-26: 初回登録
