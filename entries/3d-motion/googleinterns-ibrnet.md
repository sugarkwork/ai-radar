---
name: "IBRNet: Learning Multi-View Image-Based Rendering"
genre: "3d-motion"
url: "https://github.com/googleinterns/IBRNet"
repo: "googleinterns/IBRNet"
license: "Apache-2.0"
stars: 524
language: "Python"
created: "2021-02-18"
updated: "2024-10-04"
forks: 51
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6992
archived: true
flags: ["unverified"]
risk_notes: "READMEの対応環境はPython 3.7、PyTorch 1.5、CUDA 10.2。推論はGPU機種により1000×800画像あたり30秒から1分超と記載され、実行時間の最適化は十分でない。READMEの記載内容を独立に実機検証したものではない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137579338686148916"]
fetched_at: "2026-12-29T03:52:08.051107+00:00"
---

# IBRNet: Learning Multi-View Image-Based Rendering

## 出来ること

- 複数の入力画像とカメラ情報を使って、実写シーンの新しい視点を描画し、滑らかなカメラパスの動画を生成する。事前学習済みモデルを使った評価・描画に加え、学習や特定シーンへのファインチューニングにも対応する。

## 目的・背景

- CVPR 2021論文「IBRNet: Learning Multi-View Image-Based Rendering」のPyTorch実装。シーンごとの最適化をせずに新規視点を描画する方法として紹介されている。入力画像の配置や視点選択が描画に関わり、READMEは新しいカメラ分布では独自の視点選択方法が必要になる場合があると説明している。

## 依存関係

- READMEではGit submoduleを含めたcloneと、`environment.yml`を使ったConda環境作成を案内している。

## 実行条件

- README記載のテスト環境はPython 3.7、PyTorch 1.5、CUDA 10.2。評価・描画には設定ファイルと事前学習済みモデル、学習データが必要。READMEは推論にGPUを想定し、1000×800画像の描画時間をGPU機種により30秒から1分超と記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --recurse-submodules https://github.com/googleinterns/IBRNet`で取得する。
2. `conda env create -f environment.yml`、`conda activate ibrnet`で環境を作る。
3. READMEの案内に従い事前学習済みモデルと評価データを用意し、設定ファイルのパスを指定する。
4. 評価は`cd eval/`の後に`python eval.py --config ../configs/eval_llff.txt`、滑らかなカメラパスの動画描画は`python render_llff_video.py --config ../configs/eval_llff.txt`を実行する。

## 変更履歴

- 2026-12-29: 初回登録
