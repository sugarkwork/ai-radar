---
name: "Relight"
genre: "other"
url: "https://github.com/harri665/relight"
repo: "harri665/relight"
license: "unknown"
stars: 0
language: "Python"
created: "2026-09-28"
updated: "2026-10-09"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 15
size_kb: 90777
archived: false
flags: ["unverified"]
risk_notes: "README記載のRTX 3080での処理時間・速度向上は作者の説明で、独立した実測ではありません。リポジトリのライセンスは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136756907482227152"]
fetched_at: "2026-12-26T21:02:51.537831+00:00"
---

# Relight

## 出来ること

- シーンごとに学習したモデルをブラウザー上で実行し、球状ライトの位置・大きさ・色を操作して再ライティングできます。WebGPUに対応しない環境ではWebGL2へフォールバックします。ライトの寄与を比較するAccuracyタブと、描画または画像で指定した目標にライト設定を合わせるPaint & Optimize機能もREADMEに記載されています。

## 目的・背景

- EGSR 2026の論文「Neural Render Proxies for Interactive and Differentiable Lighting」の再実装として説明されています。Python側でシーンごとの小型ネットワークを学習し、ブラウザー側でインタラクティブな再ライティングと逆ライティングを行う構成です。

## 依存関係

- ビューアーのREADME記載依存はNode.js 20.19以上（Vite 7）です。学習パイプラインにはNVIDIA GPUとCUDAが必要で、PyTorch、Mitsuba、NumPy、Pillow、triton-windows、oidn、usd-coreのインストール例があります。

## 実行条件

- 同梱済み学習モデルでビューアーを起動する場合、READMEではPython不要とされています。`npm install`、`npm run install:all`、`npm run dev`で起動します。独自モデルの学習にはNVIDIA GPUとCUDAが必要です。USDシーンはカメラ・ジオメトリ・マテリアル等に対応範囲があり、曲線・点・ボリュームはスキップされ、Subdivision surfaceは制御メッシュとして描画されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビューアーはリポジトリのルートで`npm install`、`npm run install:all`、`npm run dev`を実行します。独自USDシーンの例は、`sample_paths.py`にシーンを渡してサンプルし、`train.py`で学習、`export.py`で書き出す手順です。READMEには各コマンド例と設定項目が掲載されています。

## 変更履歴

- 2026-12-26: 初回登録
