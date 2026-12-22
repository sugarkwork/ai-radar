---
name: "Talking Head(?) Anime from A Single Image 3 Demo"
genre: "3d-motion"
url: "https://github.com/pkhungurn/talking-head-anime-3-demo"
repo: "pkhungurn/talking-head-anime-3-demo"
license: "MIT"
stars: 1053
language: "Python"
created: "2022-06-29"
updated: "2023-08-29"
forks: 107
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1677
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順や動作は独立に検証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135042863406961014"]
fetched_at: "2026-12-22T00:38:19.036294+00:00"
---

# Talking Head(?) Anime from A Single Image 3 Demo

## 出来ること

- 公式READMEによると、単一画像からアニメキャラクターを動かすデモで、manual_poserでは顔の表情・頭部と身体の回転・呼吸に伴う胸部の動きをGUIで操作できる。ifacialmocap_puppeteerでは顔の動きをキャラクターへ転送する。

## 目的・背景

- プロジェクト「Talking Head(?) Anime from A Single Image 3: Now the Body Too」のデモプログラムを提供するリポジトリ。READMEは機能の説明と実行手順を掲載している。

## 依存関係

- README記載のデスクトップ実行環境はPython 3.8以上、CUDA対応PyTorch 1.11.0以上、SciPy 1.7.3以上、wxPython 4.1.1以上、Matplotlib 3.5.1以上。GPUドライバーと、インストールするPyTorchに対応するCUDA Toolkitが必要。ifacialmocap_puppeteerには対応するiOS端末とiFacialMocapアプリも必要。

## 実行条件

- READMEは両プログラムに近年の高性能なNvidia GPUが必要と説明し、Titan RTXでの作者の使用経験とRTX 2080/3080以上を例示している。モデルファイルをDropboxから取得してリポジトリ直下のdata/modelsへ展開する手順がある。モデルファイルのライセンスはREADMEでCC BY 4.0と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従いPython環境を用意し、モデルファイルをdata/modelsへ展開する。manual_poserのデスクトップ版はリポジトリルートで `python tha3/app/manual_poser.py` を実行する。モデル変種は `--model` で指定でき、省略時はstandard_float。手軽に試す場合はREADME記載のGoogle Colabリンクを利用できる。

## 変更履歴

- 2026-12-22: 初回登録
