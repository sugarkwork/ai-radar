---
name: "See-through"
genre: "image-gen"
url: "https://github.com/shitagaki-lab/see-through"
repo: "shitagaki-lab/see-through"
license: "Apache-2.0"
stars: 6561
language: "Python"
created: "2026-03-31"
updated: "2026-11-14"
forks: 566
open_issues: 30
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 7162
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「パイプライン全体の費用が0ドル」や、VTuber用の追跡・配信まで一体で動作するという説明は、このREADMEでは確認できない。READMEが説明するのは主に画像のレイヤー分解とPSD出力。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138598548673265865"]
fetched_at: "2027-01-01T11:41:57.814241+00:00"
---

# See-through

## 出来ること

- 単一のアニメイラストを、推定した描画順に沿って最大23の意味的レイヤーへ分解し、レイヤー付きPSDとして出力する。READMEでは中間成果物として深度マップとセグメンテーションマスクも挙げている。

## 目的・背景

- 静止したアニメイラストから、操作可能な2.5Dモデルへ変換する研究プロジェクト。READMEでは、透明レイヤーの生成と疑似深度推定を組み合わせる方法を説明している。

## 依存関係

- READMEのセットアップ例はPython 3.12、PyTorch 2.8.0、torchvision 0.23.0、torchaudio 2.8.0（CUDA 12.8用）、およびrequirements.txt。本文にはAMD ROCm向けの別インストール例もある。本文記載の追加機能にはdetectron2、SAM2、mmcv/mmdetがあり、必要に応じて別のrequirementsファイルから導入する。

## 実行条件

- READMEは、1280解像度で標準パイプラインが約12〜16 GB VRAMを必要とすると記載。12 GB GPU向けにgroup offload、8 GB GPU向けにNF4量子化またはblock swapの手順を掲載している。オンラインHugging Faceデモは登録が必要で、READMEによれば1日あたり1〜2回程度のPSD抽出が可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 環境をセットアップし、リポジトリルートから `python inference/scripts/inference_psd.py --srcp assets/test_image.png --save_to_psd` を実行する。出力先の既定値は `workspace/layerdiff_output/`。READMEでは入力ディレクトリを指定した一括処理例、深度による追加分割例、VRAM節約用のオプションも説明している。

## 変更履歴

- 2027-01-01: 初回登録
