---
name: "Text2Room"
genre: "3d-motion"
url: "https://github.com/lukasHoel/text2room"
repo: "lukasHoel/text2room"
license: "MIT"
stars: 1095
language: "Python"
created: "2023-03-21"
updated: "2023-11-15"
forks: 72
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9276
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順の実用性・再現性は未確認（unverified）。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134227244977389769"]
fetched_at: "2026-12-21T23:54:21.818476+00:00"
---

# Text2Room

## 出来ること

- テキストプロンプトから、テクスチャ付き3Dメッシュを生成する。READMEでは生成シーンのメッシュ、レンダリング画像、深度画像、設定やカメラ姿勢のメタデータを出力すると説明している。

## 目的・背景

- ICCV 2023論文「Text2Room」の公式ソースコードリポジトリ。READMEの説明では、2Dテキスト画像生成モデルを使ってテキストプロンプトからテクスチャ付き3Dメッシュを生成する。

## 依存関係

- README記載の準備手順は、Python 3.9のconda環境を作成し、requirements.txtをインストールした後、PyTorch3Dを公式手順に従って導入する流れ。深度inpaintingモデルの重みとしてIronDepthのnormal_scannet.ptとirondepth_scannet.ptを取得し、text2room/checkpointsに置く。テキスト画像生成モデルの重み取得は任意と記載されている。

## 実行条件

- READMEの例ではLinux上でPyTorch 1.13.1、CUDA 11.7、PyTorch3D 0.7.2を使ったと記載。これらはREADMEに示された例であり、他環境での動作条件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従ってconda環境を作成し、requirements.txtとPyTorch3Dを導入する。IronDepthの指定された重みを取得してtext2room/checkpointsに置いた後、リポジトリのルートで `python generate_scene.py` を実行する。既定ではliving roomシーンを生成し、出力は `text2room/output` に保存するとREADMEにある。

## 変更履歴

- 2026-12-22: 初回登録
