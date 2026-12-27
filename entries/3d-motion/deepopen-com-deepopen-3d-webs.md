---
name: "DeepOpen-3d-webs"
genre: "3d-motion"
url: "https://github.com/deepopen-com/deepopen-3d-webs"
repo: "deepopen-com/deepopen-3d-webs"
license: "unknown"
stars: 1059
language: "Python"
created: "2026-10-26"
updated: "2026-11-05"
forks: 103
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 31416
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できない。本文で確認できたREADME範囲にライセンス条件の記載はないため、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131984965340664069"]
fetched_at: "2026-12-27T03:50:20.395229+00:00"
---

# DeepOpen-3d-webs

## 出来ること

- 参照画像とプロンプトを入力して3Dシーンを生成し、生成時に空間を観察するカメラ軌道と、最終映像を動かすレンダー軌道を別々に指定できる。GaussianをPLYとして出力し、カラーアニメーションと深度アニメーションを生成できる。READMEによると、ブラウザー上でGaussian点群をプレビューし、PLYをダウンロードできる。

## 目的・背景

- READMEでは、深度推定、画像補完、3D表現、カメラのフライスルーを一つのインターフェースにまとめ、単一画像から空間を見回せるシーンを作ることを目的としている。

## 依存関係

- README記載の構成は、Gradio 3.50、Python 3.9、FastAPI、Starlette、Uvicorn、Pillow、NumPy、imageio、LucidDreamer、ZoeDepth、3D Gaussian Splatting rasterization、simple-knn。Web用、通常用、CUDA用で依存関係ファイルが分かれている。

## 実行条件

- READMEによると、Docker Engine 24以降とdocker composeが必要で、既定のデモモードはGPU不要。フル生成モードはNVIDIA GPU（VRAM 16 GB推奨）、NVIDIA Container ToolkitまたはローカルCUDA環境、CUDA用依存関係とコンパイル済みサブモジュールを必要とし、起動時に拡散モデルとZoeDepthの重みを取得する。重み用キャッシュは約30 GBを見込む。デモモードではギャラリーのデモ素材とタスク再生を利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの記載に沿うと、Docker Composeでデモ構成を起動し、8090番ポートのWeb UIを開く。Scene Generationで参照画像とプロンプトを指定し、One-Click Generateでプレビュー、カラーアニメーション、深度アニメーションをまとめて生成するか、Gaussian生成と動画レンダーを段階的に実行する。CUDA環境ではLD_DEMO_MODE=0でフル生成エンジンを利用する。

## 変更履歴

- 2026-12-27: 初回登録
