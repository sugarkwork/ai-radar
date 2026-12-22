---
name: "SyncStream: Implicit Two-View Video Streaming"
genre: "video-gen"
url: "https://github.com/ebartrum/syncstream"
repo: "ebartrum/syncstream"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "README記載の性能値（B200で初フレーム0.9秒など）は作者側の報告で、独立した実機確認はありません。実行にはCUDA対応のPyTorch環境と大容量GPUメモリが必要で、テキストエンコーダだけでGPUメモリ11 GBとREADMEにあります。実用性・再現性は未確認です。"
stars: 0
forks: 1
open_issues: 0
size_kb: 48621
language: "Python"
created: "2026-12-03"
updated: "2026-12-21"
archived: false
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Machinedelusion/status/2135421859730502097"]
fetched_at: "2026-12-22T20:25:54.596160+00:00"
---

# SyncStream: Implicit Two-View Video Streaming

## 出来ること

- 公式READMEによると、ひとつの動画モデルで同期した2視点動画をテキストから生成できます。また、固定カメラで撮影した既存動画を指定した相対カメラ視点から再生成できます。推論時に3D形状を再構成しない方式と説明されています。READMEはB200で初フレーム0.9秒、以降7.6組/秒と報告していますが、これは独立実測ではありません。

## 目的・背景

- 2視点を同時に生成し、長い動画にも対応するストリーミング方式として紹介されています。studentモデルは12フレーム単位・4ステップで生成し、teacherは最大81フレームを50ステップで生成します。これらはREADMEの説明です。

## 依存関係

- README記載のセットアップではPython 3.11、CUDAドライバーに合うPyTorchとtorchvision、requirements.txtを使います。flash-attnは任意です。初回実行時にSyncStreamチェックポイントとWan2.1-T2V-1.3B由来のテキストエンコーダ、tokenizer、VAEをHugging Faceから取得します。

## 実行条件

- READMEはCUDA対応環境を前提にしており、例としてCUDA 12.8向けPyTorchのインストールを示しています。テキストエンコーダのumT5だけでGPUメモリ11 GBを使うと記載され、--offloadでエンコード時以外はCPUに置けます。READMEの既存動画入力例は静止カメラで撮影した動画を対象とし、先頭の指定フレームを480x832に合わせて中央クロップします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `git clone https://github.com/ebartrum/syncstream.git && cd syncstream`。続けて`conda create -n syncstream python=3.11 && conda activate syncstream`を実行し、CUDAドライバーに合うPyTorchを導入して`pip install -r requirements.txt`を実行します。テキストからの生成例は`python t2mv.py --camera az --prompt_file examples/prompts/couple.txt`。既存動画の再アングル例は`python reangle.py --video examples/videos/podcaster.mp4 --prompt_file examples/captions/podcaster.txt --camera az`です。

## 変更履歴

- 2026-12-22: 初回登録
