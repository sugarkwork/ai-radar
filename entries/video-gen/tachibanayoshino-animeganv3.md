---
name: "AnimeGANv3"
genre: "video-gen"
url: "https://github.com/TachibanaYoshino/AnimeGANv3"
repo: "TachibanaYoshino/AnimeGANv3"
license: "unknown"
stars: 2061
language: "Python"
created: "2021-12-16"
updated: "2025-08-23"
forks: 269
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 368295
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはREADMEの表示と取得済み情報から確認できません。モデルや学習データの個別利用条件も、このREADMEだけでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:38:13.387338+00:00"
---

# AnimeGANv3

## 出来ること

- READMEでは、ONNXモデルを使った画像からアニメ調への変換と、動画からアニメ調への変換を案内しています。作者はHayao、Shinkaiなど複数スタイルの作例を掲載しています。

## 目的・背景

- READMEに記載された論文題名は「A Novel Double-Tail Generative Adversarial Network for Fast Photo Animation」です。

## 依存関係

- READMEの手順では、リポジトリをcloneした後に `pip install -r requirements.txt` を実行します。具体的な依存パッケージの一覧や版は、提示されたREADME本文から確認できません。

## 実行条件

- READMEはPythonスクリプトによるONNX推論を案内しています。OS、Pythonの対応版、ハードウェア要件はREADME本文で確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneしてディレクトリへ移動します。
2. `pip install -r requirements.txt` を実行します。
3. 画像は `python deploy/test_by_onnx.py -i inputs/imgs/ -o output/results -m deploy/AnimeGANv3_Hayao_36.onnx`、動画は `python tools/video2anime.py -i inputs/vid/1.mp4 -o output/results -m deploy/AnimeGANv3_Hayao_36.onnx` の形式で実行します。

## 変更履歴

- 2026-12-25: 初回登録
