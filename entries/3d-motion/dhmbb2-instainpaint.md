---
name: "InstaInpaint"
genre: "3d-motion"
url: "https://github.com/dhmbb2/InstaInpaint"
repo: "dhmbb2/InstaInpaint"
license: "MIT"
stars: 62
language: "Python"
created: "2025-05-22"
updated: "2026-05-01"
forks: 1
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 168496
archived: false
flags: ["unverified"]
risk_notes: "0.4秒で生成、従来手法比1000倍高速、ベンチマーク性能などはREADMEの著者による主張で、独立検証は確認していません。READMEの推論例はSpin-NeRFデータセットとチェックポイントを使用します。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136688458206736420"]
fetched_at: "2026-12-26T08:15:28.587982+00:00"
---

# InstaInpaint

## 出来ること

- 2Dの編集済み参照画像と、変更箇所をマスクした複数視点画像を使って、別視点からレンダリング可能な3Dシーンのインペインティングを行う研究実装です。READMEでは、2Dインペイント案から3Dシーンを生成する参照ベースのfeed-forward方式と説明されています。

## 目的・背景

- 一つの視点で行った編集を3Dシーンへ反映し、別視点でも扱えるようにすることを目的としています。0.4秒での生成、従来手法比1000倍の高速化、標準ベンチマークでの性能はREADMEに記載された著者の主張です。

## 依存関係

- READMEのセットアップではPython 3.10、CUDA 12.4向けのPyTorch 2.5.1一式、requirements.txt記載の依存関係を使います。異なるCUDAバージョンではrequirements.txt内のflash-attn事前ビルドwheelを更新するよう記載されています。

## 実行条件

- READMEの推論例は、前処理済みSpin-NeRFデータセットとHugging Face上のチェックポイントを取得し、CUDA_VISIBLE_DEVICES=0でscripts/test_inpaint_spinnerf.shを実行します。学習例ではDL3DV_960P、事前学習チェックポイント、SAM2によるインスタンスマスクと深度のキャッシュを使い、8 GPUのコマンドが示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、Python 3.10のconda環境を作成、CUDA 12.4向けPyTorch 2.5.1とrequirements.txtの依存関係を導入します。次にSpin-NeRFデータセットとチェックポイントを取得し、CUDA_VISIBLE_DEVICES=0 bash scripts/test_inpaint_spinnerf.shを実行します。結果はoutputs/spinnerf_evalに出力されます。

## 変更履歴

- 2026-12-26: 初回登録
