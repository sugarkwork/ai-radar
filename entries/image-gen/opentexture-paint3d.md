---
name: "Paint3D"
genre: "image-gen"
url: "https://github.com/OpenTexture/Paint3D"
repo: "OpenTexture/Paint3D"
license: "Apache-2.0"
stars: 817
language: "Python"
created: "2023-11-30"
updated: "2024-11-05"
forks: 44
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 40140
archived: false
flags: []
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
risk_notes: ""
sources: ["https://x.com/thegreatest_sv/status/2121991111648399669"]
fetched_at: "2026-12-19T12:25:40.267518+00:00"
---

# Paint3D

## 出来ること

- 公式READMEは、テキストまたは画像を条件に、未テクスチャの3Dメッシュ向けに高解像度のUVテクスチャマップを生成するフレームワークと説明している。粗テクスチャ生成と精細化の2段階パイプラインを記載。READMEは2K出力、照明情報を含まない多様なテクスチャを生成すると述べている。

## 目的・背景

- READMEによると、2Dモデル由来の粗いテクスチャに生じる未完成領域や照明アーティファクトを、UV InpaintingおよびUVHD拡散モデルによる形状を考慮した精細化で改善する設計。性能の独立検証はこの資料からは確認できない。

## 依存関係

- READMEのセットアップ手順はenvironment.yamlによるConda環境作成と kaolin==0.13.0 のインストールを示す。また、PyTorch 1.12.1とCUDA 11.6を用いたCentOS 7環境でテストしたと記載し、依存ライブラリとしてPyTorch3D、PyTorch Lightningにも言及している。

## 実行条件

- README記載のテスト環境はCentOS 7、PyTorch 1.12.1、CUDA 11.6。テキスト条件の例ではControlNetモデルの取得と設定ファイル内パスの変更が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのテキスト条件例: `conda env create -f environment.yaml` を実行し、対応するTorch/CUDA向けの手順で `pip install kaolin==0.13.0` を行う。ControlNetモデルを用意して設定ファイルのパスを設定し、`python pipeline_paint3d_stage1.py --sd_config controlnet/config/depth_based_inpaint_template.yaml --render_config paint3d/config/train_config_paint3d.py --mesh_path demo/objs/Suzanne_monkey/Suzanne_monkey.obj --outdir outputs/stage1` で粗テクスチャを生成する。続いて `python pipeline_paint3d_stage2.py --sd_config controlnet/config/UV_based_inpaint_template.yaml --render_config paint3d/config/train_config_paint3d.py --mesh_path demo/objs/Suzanne_monkey/Suzanne_monkey.obj --texture_path outputs/stage1/res-0/albedo.png --outdir outputs/stage2` で精細化する。これはREADME掲載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-19: 初回登録
