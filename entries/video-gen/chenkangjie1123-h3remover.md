---
name: "H3Remover"
genre: "video-gen"
url: "https://github.com/chenkangjie1123/H3Remover"
repo: "chenkangjie1123/H3Remover"
license: "unknown"
language: "Python"
created: "2026-11-18"
updated: "2026-11-28"
open_issues: 1
commit_cadence: "weekly"
size_kb: 76941
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はMiniMax-H3ベースと説明するが、READMEの推論用ベース重みはRef2VAと記載されている。READMEの記述に合わせて本文を修正。 READMEではアダプターとRef2VAベースモデルの配布ページでライセンスへの同意が必要になる場合があると記載。リポジトリ自体のコードライセンスはREADMEに記載がなく、利用条件は不明。投稿文の「MiniMax-H3-based」という説明はREADMEのRef2VAベースモデル記載と食い違う。README記載の手順・機能は独立実測されていない。 GitHub APIでライセンスを確認できていません。"
stars: 29
forks: 0
commits_30d: 8
commits_90d: 27
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123672697422958662"]
fetched_at: "2026-12-25T11:33:34.038985+00:00"
---

# H3Remover

## 出来ること

- 動画と白黒マスクを入力し、白で指定した物体を除去してMP4を出力する推論コードを含む。READMEは、物体と関連する視覚効果を除去し、周囲のシーンを保つことを目的・機能として説明している。ローカルGradioエディター、例動画とマスク、任意の自動マスク機能も案内されている。これらの効果はREADMEの説明であり、独立実測ではない。

## 目的・背景

- READMEによると、ペアになった物体除去前後の動画を使わずに動画の物体除去を行うことを目指す。学習ガイドでは、凍結したRef2VAバックボーン上のLoRAアダプターをDiffusionARTで更新すると説明されている。

## 依存関係

- README記載の参照環境はLinux、NVIDIA GPU、FFmpeg、Python 3.13、PyTorch 2.10.0、CUDA 13。追加依存関係はrequirements.txtからインストールする手順。自動マスク機能には別途モデルと各Python実行ファイルの設定が必要とされる。

## 実行条件

- READMEの例では、動画とマスクの寸法・フレーム数・FPSを一致させる。出力例は無音の124フレーム、24 FPS、960×544のMP4で、入力は少なくとも5.17秒必要。長い入力は先頭区間を使うと記載。ライブ推論はローカルCUDA GPUと取得した重みを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、Linux環境でリポジトリを取得し、Python 3.13の環境を作成、指定のPyTorchとrequirements.txtを導入、FFmpegをインストールする。次に `python download_weights.py` で重みを取得し、`python infer.py --video examples/street/source.mp4 --mask examples/street/mask.mp4 --output outputs/result.mp4` を実行する。白いマスク領域が除去対象。重みページでアクセス許可が求められる場合は、ページ上のライセンスに同意して認証後に再試行するようREADMEにある。

## 変更履歴

- 2026-12-25: 初回登録
