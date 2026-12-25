---
name: "VACE"
genre: "video-gen"
url: "https://github.com/ali-vilab/VACE"
repo: "ali-vilab/VACE"
license: "Apache-2.0"
stars: 4110
language: "Python"
created: "2025-03-08"
updated: "2025-10-17"
forks: 306
open_issues: 61
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4497
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・対応条件に基づく登録です。実機での動作は独立確認していません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:38:33.326842+00:00"
---

# VACE

## 出来ること

- 公式READMEによると、テキストプロンプトに任意の動画・マスク・画像を組み合わせ、参照動画からの生成（R2V）、動画から動画への編集（V2V）、マスク付き動画編集（MV2V）を行うモデルです。移動・置換・参照・拡張・アニメーションなどの用途を挙げています。これらはREADME上の機能説明で、個別の出力品質は独立確認していません。

## 目的・背景

- 動画生成と編集の複数タスクを一つのモデルで扱い、組み合わせて利用することを目的としています。

## 依存関係

- READMEの推論セットアップ例はPython 3.10.13、CUDA 12.4、PyTorch 2.5.1以上を記載しています。Wan2.1ベースまたはLTX-Video 0.9ベースを使う場合は、それぞれの追加パッケージを導入します。前処理ツールには別途requirements/annotator.txtの依存関係があります。

## 実行条件

- README記載のテスト環境はPython 3.10.13、CUDA 12.4、PyTorch 2.5.1以上です。推論には選択したベースモデルをmodels/へ配置する手順が記載されています。モデルごとにライセンスが異なり、READMEは各モデルが元モデルのライセンスを継承するとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、リポジトリを取得して依存関係と利用するベースモデル用パッケージを導入し、ベースモデルをmodels/へ配置します。動画の深度処理例は `python vace/vace_pipeline.py --base wan --task depth --video assets/videos/test.mp4 --prompt 'xxx'`。bbox指定のインペインティング例は `python vace/vace_pipeline.py --base wan --task inpainting --mode bbox --bbox 50,50,550,700 --video assets/videos/test.mp4 --prompt 'xxx'` です。出力動画と中間ファイルは既定で `./results/` に保存されるとREADMEにあります。

## 変更履歴

- 2026-12-25: 初回登録
