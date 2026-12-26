---
name: "Grog3D"
genre: "3d-motion"
url: "https://github.com/facebookresearch/grog3d"
repo: "facebookresearch/grog3d"
license: "unknown"
stars: 130
language: "Python"
created: "2026-12-07"
updated: "2026-12-11"
forks: 8
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 6598
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能比較は著者による報告で、独立した再現確認はしていない。モデル重みは約25 GBと記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2132599764361642216"]
fetched_at: "2026-12-26T13:03:17.646092+00:00"
---

# Grog3D

## 出来ること

- 1枚以上の未ポーズ画像から、見えている形状と未観測部分を含むシーンメッシュを生成する。任意でPBR材質を生成してメッシュにベイクし、テクスチャ付きGLBを書き出せるとREADMEに記載されている。メッシュ出力はPLY。

## 目的・背景

- フィードフォワード再構成は可視部分を復元する一方で欠損を残し、画像からの3D生成は単一オブジェクト中心になりやすいという課題に対し、再構成器が予測した点群で3D生成器を条件付ける手法。READMEのベンチマーク結果は著者による報告。

## 依存関係

- README記載の環境はPython 3.11、PyTorch 2.8.0（CUDA 12.8）、xformers。導入時にflash-attn、nvdiffrast、同梱CUDA拡張、grog3dをビルドする。推論にはLinux x86_64、NVIDIA GPU（メモリ48 GB以上）、condaが必要とされる。

## 実行条件

- 全画像を同じサイズにし、画像ファイルまたは画像ディレクトリを入力する。出力座標系は先頭画像のカメラ基準。重みはHugging Faceのfacebook/grog3dから取得し、既定の保存先は~/.cache/grog3d（約25 GB）。READMEではH100、A100、A40でテストしたと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/facebookresearch/grog3d.git`、`cd grog3d`、`conda env create -f environment.yml`、`conda activate grog3d`、`bash install.sh`。続けて `python run.py view0.png view1.png view2.png view3.png --out out/` を実行。PLYメッシュと実行設定のJSONが出力される。テクスチャ付きGLBの例は `python example.py`。

## 変更履歴

- 2026-12-26: 初回登録
