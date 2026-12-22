---
name: "CoTracker3"
genre: "3d-motion"
url: "https://github.com/facebookresearch/co-tracker"
repo: "facebookresearch/co-tracker"
license: "unknown"
stars: 5245
language: "Jupyter Notebook"
created: "2023-07-13"
updated: "2026-03-03"
forks: 397
open_issues: 103
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55284
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「GPT-6.3 Astraですべての動画を制作」「すべて無料」という主張は、このリポジトリのREADMEでは確認できないため、CoTrackerの説明には含めていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Y0urDumble/status/2134381434077098235"]
fetched_at: "2026-12-21T17:24:37.486679+00:00"
---

# CoTracker3

## 出来ること

- 動画内の任意の点を追跡できる。点は手動で選ぶか、任意のフレーム上でグリッド状にサンプリングでき、複数の点を準密な集合として同時に追跡するモードもREADMEに記載されている。

## 目的・背景

- READMEはCoTrackerを高速なTransformerベースの動画内点追跡モデルと説明し、Optical Flowの利点を点追跡に取り入れるとしている。これはREADMEの説明であり、独立した性能評価は確認していない。

## 依存関係

- ローカル導入にはPyTorchとTorchVisionが必要。開発版はリポジトリをcloneして `pip install -e .` を実行し、`matplotlib flow_vis tqdm tensorboard` もインストールする。READMEのオフラインPyTorch Hub例では `imageio[ffmpeg]` も使う。

## 実行条件

- READMEはCUDA対応のPyTorchとTorchVisionを強く推奨し、小規模な処理ならCPUでも実行できるとしている。ローカル利用ではGPUを強く推奨。動画フレームをPyTorch tensorに変換し、オフラインまたはオンラインの事前学習済みモデルを使う例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのオフライン例では、まず `pip install imageio[ffmpeg]` を実行する。動画フレームを読み込んで `B T C H W` 形式のtensorに変換し、`torch.hub.load("facebookresearch/co-tracker", "cotracker3_offline").to(device)` でモデルを読み込む。`cotracker(video, grid_size=10)` を呼び出すと、追跡座標 `pred_tracks` と可視性 `pred_visibility` が返る。例では `device='cuda'` を指定している。

## 変更履歴

- 2026-12-22: 初回登録
