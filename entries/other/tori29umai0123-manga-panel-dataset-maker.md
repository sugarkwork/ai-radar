---
name: "manga-panel-dataset-maker"
genre: "other"
url: "https://github.com/tori29umai0123/manga-panel-dataset-maker"
repo: "tori29umai0123/manga-panel-dataset-maker"
license: "MIT-0"
stars: 1
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 15154
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tori29umai/status/2133710978131066884"]
fetched_at: "2026-12-24T22:09:12.546899+00:00"
---

# manga-panel-dataset-maker

## 出来ること

- 漫画のコマを合成し、レイヤー分解と領域・bbox検出に使える学習データを生成する。完成画像、透過レイヤー、ラベル、重なりと話者の関係を出力する。

## 目的・背景

- READMEでは、合成データセット manga-panel-dataset を作るプログラムと説明されている。素材は画像生成モデルで作り、Pythonで組み合わせる構成。

## 依存関係

- Python 3.11以上が必要。合成とラベル書き出しはCPUのみで動作するとREADMEに記載。素材生成にはComfyUIの新しい版とNVIDIA GPUが必要で、標準ノードを使う。README記載の確認環境はWindows 11、Python 3.13、ComfyUI 0.48.0、RTX 5090。

## 実行条件

- READMEはLinux（DGX Sparkを含む）向けのコマンドを掲載し、WindowsではGit Bashを使い、`.venv/bin/python`を`.venv/Scripts/python`に読み替えるよう案内している。Ming-ImageとMOSS-ImageのモデルファイルをComfyUIの指定ディレクトリに配置し、`config.json`にComfyUIのアドレスを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python3 -m venv .venv`を作成し、`.venv/bin/pip install -r requirements.txt`で依存関係を入れる。2. `config.example.json`を`config.json`にコピーしてComfyUIのアドレスを設定し、`check_setup.py`を実行する。3. READMEの手順に従って吹き出し形状、シーン、人物、場所、ショット、漫符などの素材を生成する。4. `remix.py --n 24 --seed 91 --out ...`で配置を作り、`compose_set.py`と`export_labels.py`で合成・ラベルを書き出す。

## 変更履歴

- 2026-12-24: 初回登録
