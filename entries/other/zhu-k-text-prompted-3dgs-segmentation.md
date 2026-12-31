---
name: "Prompt-GS: Segment Anything in 3D Gaussians using Multi-View Text Prompting"
genre: "other"
url: "https://github.com/Zhu-K/text-prompted-3dgs-segmentation"
repo: "Zhu-K/text-prompted-3dgs-segmentation"
license: "unknown"
stars: 8
language: "Jupyter Notebook"
created: "2024-04-05"
updated: "2025-01-10"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 171072
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスを記載しておらず、GitHub APIでもライセンスはunknown。利用条件は不明。実行時には出力先へcameras.jsonとcfg_argsを手動で追加する必要があるとREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138424915321594131"]
fetched_at: "2026-12-31T19:33:29.687786+00:00"
---

# Prompt-GS: Segment Anything in 3D Gaussians using Multi-View Text Prompting

## 出来ること

- 公式READMEによると、Lang-SAMで複数の異なる視点からテキスト指定した物体の初期点を取得し、3D Gaussianの物体セグメンテーションに使う実装です。READMEは、カメラ位置と向きに基づくK-Means clusteringで視点を選ぶと説明しています。Gaussian Decomposition機能は未実装です。

## 目的・背景

- 元の「Segment Anything in 3D Gaussians」実装に、複数視点のテキストプロンプトで初期点を得る機能を加えた非公式実装です。READMEは、異なる視点から初期点を選ぶことでセグメンテーションが改善すると述べています。これはREADME作者の説明であり、独立した実測としては確認していません。

## 依存関係

- READMEではLang-SAMと、レンダリングに元のGaussian Splattingコードベースを使用すると説明しています。その他の依存パッケージやバージョンは、添付READMEからは確認できません。

## 実行条件

- README記載の `main_segment.py` は、学習済み3D Gaussian PLY、`cameras.json`、シーン画像フォルダー、出力先などを引数に取ります。実行前に出力先へ `cameras.json` と `cfg_args` を手動で追加する必要があると記載されています。レンダリング例では `--data_device cuda` を指定します。OSや必要なGPU環境の詳細はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEが案内するSPIn-NeRFデータセットを用意します。2. `main_segment.py` に `--gaussian_file`、`--camera_file`、`--images`、`--output`、`--name` を指定して実行します。必要に応じて `--white` を指定すると、セグメント済みGaussian PLYの白色コピーを作るとREADMEにあります。3. README記載のGaussian Splatting側の変更を使って `render.py` を実行します。4. 必要に応じて `metrics.py` を実行します。

## 変更履歴

- 2026-12-31: 初回登録
