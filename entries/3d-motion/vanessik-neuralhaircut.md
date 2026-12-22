---
name: "Neural Haircut: Prior-Guided Strand-Based Hair Reconstruction"
genre: "3d-motion"
url: "https://github.com/Vanessik/NeuralHaircut"
repo: "Vanessik/NeuralHaircut"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはコードとモデルの利用を科学研究目的に限定し、LICENSE.txtの条件に従うとしていますが、LICENSE.txt本文は確認できていません。具体的な許諾範囲・制限は不明です。手順の実用性と再現性も独立には確認していません。 GitHub APIでライセンスを確認できていません。"
stars: 16
forks: 0
open_issues: 0
size_kb: 60342
language: "Python"
created: "2024-02-10"
updated: "2024-03-08"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135072813643890790"]
fetched_at: "2026-12-21T19:41:18.030647+00:00"
---

# Neural Haircut: Prior-Guided Strand-Based Hair Reconstruction

## 出来ること

- 公式READMEは、このリポジトリをNeural Haircutの公式推論コードと説明し、複数視点画像または単眼動画からストランド形式の髪型を作成するとしています。README上の説明であり、ここでは独立した実行確認をしていません。

## 目的・背景

- READMEに掲載された論文情報は「Neural Haircut: Prior-Guided Strand-Based Hair Reconstruction」（ICCV 2023）です。READMEは、論文で使用した元データと再構成結果を得るには作者へメールで連絡するよう案内しています。

## 依存関係

- READMEの手順では、Conda環境を`neural_haircut.yaml`から作成し、k-diffusion、NeuS、MODNet、CDGNetのサブモジュールを初期化します。またCDGNetとMODNetの学習済み重み、およびNeuralHaircutの学習済みモデルを取得する手順があります。サブモジュールや重みの取得・実行は確認していません。

## 実行条件

- READMEはH3dsデータセットまたは独自の単眼データセットを対象に、シーン種別を`h3ds`または`monocular`として第1段階を実行し、その後に第2段階を実行する手順を示しています。カメラフィッティングを行った場合は、第2段階で対応する設定ファイルを使うよう記載されています。READMEには具体的なOS、ハードウェア要件の記載はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、(1) リポジトリをcloneし、`conda env create -n neuralhaircut -f neural_haircut.yaml`で環境を作成して有効化、(2) サブモジュールを`git submodule update --init --recursive`で初期化し、指定されたCDGNet・MODNet・NeuralHaircutの重みを取得、(3) `python run_geometry_reconstruction.py --case CASE --conf ./configs/SCENE_TYPE/neural_strands.yaml --exp_name first_stage_SCENE_TYPE_CASE`を実行、(4) READMEが案内する`preprocess_custom_data`の手順を行う、(5) `python run_strands_optimization.py --case CASE --scene_type SCENE_TYPE --conf ./configs/SCENE_TYPE/neural_strands.yaml --hair_conf ./configs/hair_strands_textured.yaml --exp_name second_stage_SCENE_TYPE_CASE`を実行、です。`SCENE_TYPE`は`h3ds`または`monocular`とREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
