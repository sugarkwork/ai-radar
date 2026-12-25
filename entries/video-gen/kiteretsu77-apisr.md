---
name: "APISR"
genre: "video-gen"
url: "https://github.com/Kiteretsu77/APISR"
repo: "Kiteretsu77/APISR"
license: "unknown"
stars: 1155
language: "Python"
created: "2024-03-02"
updated: "2026-12-20"
forks: 68
open_issues: 21
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 11676
archived: false
flags: ["unverified"]
risk_notes: "The README states that Gradio inference automatically downloads existing weights and downsamples to 720P; full regular inference requires obtaining weights from the model zoo. The README also claims training can be done on one RTX 3090/4090; this is the authors’ statement, not an independent measurement. The supplied README excerpt does not establish a repository license. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136540732563308940"]
fetched_at: "2026-12-25T23:40:49.077561+00:00"
---

# APISR

## 出来ること

- 低品質・低解像度で劣化のあるアニメ画像と動画を復元・高画質化するアップスケーラー。READMEには画像・動画または両方を含むディレクトリを入力できる通常推論と、1回に1画像を処理する高速Gradio推論が記載されています。

## 目的・背景

- 実世界の劣化を含む低品質なアニメ画像・動画の復元と高画質化を目的とする、とREADMEは説明しています。

## 依存関係

- READMEのインストール手順はConda環境のPython 3.10、PyTorch 2.1.1、torchvision 0.16.1、torchaudio 2.1.1とrequirements.txtを指定しています。FFmpegは学習とデータセット整備にのみ必要で、推論には不要と記載されています。

## 実行条件

- ローカルGradio推論は `python app.py` で起動。READMEによると高速推論では重みを自動取得して入力を720Pに縮小し、1回に1画像を処理します。通常推論ではModel Zooから重みを取得して `pretrained` に置き、`python test_code/inference.py --input_dir XXX --weight_path XXX --store_dir XXX` を実行します。通常推論は単一画像・動画、または画像と動画が混在するディレクトリに対応すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. CondaでPython 3.10の環境を作り、README指定のPyTorch一式と `requirements.txt` をインストールします。2. 高速推論はリポジトリ直下で `python app.py`。通常推論はModel Zooの重みを `pretrained` に置いて、`python test_code/inference.py --input_dir XXX --weight_path XXX --store_dir XXX` を実行します。重み取得先とコマンドの詳細はREADME内のModel Zooへのリンクを参照してください。

## 変更履歴

- 2026-12-25: 初回登録
