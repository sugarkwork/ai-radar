---
name: "ViDiHand"
genre: "3d-motion"
url: "https://github.com/NTUYWANG103/ViDiHand"
repo: "NTUYWANG103/ViDiHand"
license: "unknown"
stars: 251
language: "Jupyter Notebook"
created: "2026-06-17"
updated: "2026-11-24"
forks: 15
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 22084
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず、利用条件は不明。投稿にあるViDiHand2の平均誤差3.0 mmと比較手法の21.5 mmは、READMEでは裏付けを確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131388554517549543"]
fetched_at: "2026-12-27T17:28:50.143053+00:00"
---

# ViDiHand

## 出来ること

- 動画から手の動きを再構成するViDiHandとViDiHand2を提供。READMEには、モデルを読み込み、動画とカメラ情報を入力してMANO表現を推論し、結果を動画として描画・保存する例がある。

## 目的・背景

- READMEは、動画拡散モデルを用いた手の動きの再構成をプロジェクトの主題としている。投稿では、ViDiHand2が手の形状の幾何制約を使って深度を推定すると説明されているが、その手法の詳細や定規による誤差値はREADME本文から確認できない。

## 依存関係

- READMEの手順は`requirements.txt`を使って依存パッケージをインストールする。個々のパッケージ名やバージョンはREADMEに記載されていない。

## 実行条件

- READMEはConda環境でPython 3.10を使う手順を示す。モデルの重みは初回利用時に`checkpoints/`へ自動ダウンロードされる。OSや必要なハードウェアの条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`conda create -n vidihand python=3.10 -y`で環境を作成し、`conda activate vidihand`、`pip install -r requirements.txt`を実行する。その後、READMEのQuick Start例に従い、`load_sample`で動画とカメラJSONを読み込み、`load_model()`で推論、`Visualizer().render_mano(...)`で描画し、`save_video(...)`で保存する。

## 変更履歴

- 2026-12-27: 初回登録
