---
name: "WonderPlay"
genre: "3d-motion"
url: "https://github.com/kyleleey/WonderPlay"
repo: "kyleleey/WonderPlay"
license: "unknown"
stars: 40
language: "Python"
created: "2026-03-03"
updated: "2026-03-03"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 165907
archived: false
flags: ["unverified"]
risk_notes: "動作要件と対応例はREADME記載の範囲。READMEではCUDA対応GPUと80GBのGPUメモリを要求し、実行例はveniceの1件のみとしている。紹介されている他の素材・動作への適用や実用性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137118796179775673"]
fetched_at: "2026-12-27T16:38:04.683429+00:00"
---

# WonderPlay

## 出来ること

- 単一画像からシーンを再構成し、物理シミュレーションで粗い3Dダイナミクスを計算した後、その結果を条件として動画生成モデルで動きの見た目を細かくし、動的3Dシーンを生成する構成。READMEは布、砂、雪、液体、煙、弾性体、剛体などを対象例として挙げている。これらの機能・対象はREADMEに記載された著者側の説明で、独立した性能評価ではない。

## 目的・背景

- 物理シミュレーションの制御性と動画生成モデルの表現力を組み合わせ、単一画像とアクションに基づく動的3Dシーン生成を目指す研究フレームワーク。

## 依存関係

- README記載の導入対象は、Python 3.10、PyTorch 2.7.1+cu126、CUDA 12.6、Genesisの改変版、複数のCUDA関連サブモジュール、RepViT、PyTorch3D、nvdiffrast、xatlasなど。詳細は公式READMEのインストール手順を参照。

## 実行条件

- READMEはCUDA対応GPUを用意するよう案内し、実行にGPUメモリ80GBが必要と記載。テスト済み環境としてPyTorch 2.7.1+cu126、CUDA 12.6を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従ってPython環境と依存関係、サブモジュールを導入する。例の第1段階は `python WonderPlay_new/run_genesis.py --config examples/configs/venice.yaml --prefix example`、第2段階は `python WonderPlay_new/run_video_model.py --input_folder 3d_result/wonderplay/venice/example/simulation --output_folder 3d_result/wonderplay/venice/example/output_video --sdedit_strengths 0.85`。

## 変更履歴

- 2026-12-27: 初回登録
