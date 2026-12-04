---
name: "TerraForge3D"
genre: "other"
url: "https://github.com/Jaysmito101/TerraForge3D"
repo: "Jaysmito101/TerraForge3D"
license: "MIT"
stars: 1271
language: "C++"
created: "2021-09-12"
updated: "2026-10-12"
forks: 117
open_issues: 18
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 662162
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120086562952163407"]
fetched_at: "2026-11-28T04:14:39.322803+00:00"
---

# TerraForge3D

## 出来ること

- 手続き型の地形生成とテクスチャ作成を行うツール。READMEでは、OpenCL 2.0を使うGPU生成とCPU生成、40以上のノードを備えるノードエディター、侵食処理、テクスチャベイク、GLSLシェーダーの編集・出力、OBJ・GLTF・GLB・STLなどへの出力を紹介している。これらはREADMEに記載された機能で、独立した実機検証はしていない。

## 目的・背景

- 地形を手続き的に生成し、ノードや手動の地形形状編集で調整するためのクロスプラットフォームツール。READMEは、GPUを利用した生成、CPU生成の選択肢、地形のプレビューや書き出しを主な用途として挙げている。

## 依存関係

- READMEではGPU生成にOpenCL 2.0を利用すると説明し、対応しないGPUではCPUメッシュ生成を使えるとしている。起動時には初回ダウンロードとキャッシュが発生するとの記載がある。具体的な依存パッケージや必要なハードウェア条件はREADMEだけでは確認できない。

## 実行条件

- 作者のREADMEによるとクロスプラットフォーム対応で、Linuxも対象としている。GPU生成にはOpenCL 2.0を利用し、非対応GPUの場合はCPU生成を利用できると説明している。初回起動時には必要なもののダウンロードとキャッシュが行われるとのこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内する配布先はGitHubのv2.3リリースページ。ダウンロード後の具体的なインストール・起動手順や対応OSの詳細は、README本文には記載されていない。チュートリアル動画とドキュメントへのリンクも案内されている。

## 変更履歴

- 2026-12-04: 初回登録
