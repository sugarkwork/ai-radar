---
name: "ToonCrafter"
genre: "video-gen"
url: "https://github.com/Doubiiu/ToonCrafter"
repo: "Doubiiu/ToonCrafter"
flags: ["unverified"]
risk_notes: "GPUメモリの目安は実装や利用方法で異なります。READMEでは公式実装で約24〜27GB、コミュニティによる削減例で約10GBとされており、同等条件での再現性は未確認です。"
stars: 6100
forks: 531
open_issues: 58
size_kb: 70584
language: "Python"
created: "2024-05-28"
updated: "2025-03-19"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Y0urDumble/status/2133611052323541323"]
fetched_at: "2026-12-18T14:10:20.078406+00:00"
---

# ToonCrafter

## 出来ること

- 2枚のカートゥーン画像の間を、事前学習済みの画像・動画拡散モデルの事前情報を利用して補間し、動画を生成します。READMEではスケッチ補間や、参照画像を使ったスケッチの着色も応用例として紹介されています。

## 目的・背景

- カートゥーン画像間の生成的な補間を行う研究用オープンソースプロジェクトです。READMEは商用製品ではなく研究上の探索と説明し、生成の成功率は保証されないとしています。

## 依存関係

- README記載の環境構築は、AnacondaでPython 3.8.5の環境を作成し、リポジトリのrequirements.txtをインストールする手順です。

## 実行条件

- README掲載のToonCrafter_512は解像度512×320、最大16フレームに対応し、A100でDDIM 50ステップの場合の目安は約24GBのGPUメモリと24秒です。推論時間はDDIMステップ数を減らすことで短縮できると説明されています。GPUメモリ使用量には実装差がある旨も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda create -n tooncrafter python=3.8.5` と `conda activate tooncrafter` で環境を作成します。2. `pip install -r requirements.txt` を実行します。3. Hugging Faceから事前学習済みToonCrafter_512を取得し、`checkpoints/tooncrafter_512_interp_v1/model.ckpt` に配置します。4. `sh scripts/run.sh` で推論します。READMEにはローカルデモの起動方法として `python gradio_app.py` も記載されています。

## 変更履歴

- 2026-12-18: 初回登録
