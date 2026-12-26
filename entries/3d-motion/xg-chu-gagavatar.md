---
name: "GAGAvatar"
genre: "3d-motion"
url: "https://github.com/xg-chu/GAGAvatar"
repo: "xg-chu/GAGAvatar"
stars: 632
forks: 63
open_issues: 9
size_kb: 3358
language: "Python"
created: "2024-09-26"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124065284214628618"]
fetched_at: "2026-12-26T10:32:53.100119+00:00"
---

# GAGAvatar

## 出来ること

- 単一画像から制御可能な3Dヘッドアバターを再構成し、別の画像や追跡済み動画をドライバーとしてアニメーションさせる手法とコードを公開。READMEはリアルタイムの reenactment をうたっていますが、これは著者側の説明であり、独立した実測結果ではありません。

## 目的・背景

- 論文タイトルは「Generalizable and Animatable Gaussian Head Avatar」。READMEではNeurIPS 2024掲載と記載されています。

## 依存関係

- READMEの手順では、git submoduleを含めた取得、conda環境の構築、改変版の3DGS rendererのインストール、リソース準備が必要です。FLAMEとtrackerのリソースには別途セットアップまたはライセンス要件があると記載されています。

## 実行条件

- READMEに記載された環境構築は `conda env create -f environment.yml` と `conda activate GAGAvatar`。OS、必要なGPUやCUDAの版など、README本文に記載のない実行条件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、リソース準備後に `python inference.py -d ./demos/examples/2.jpg -i ./demos/examples/1.jpg` で画像ドライバーを使い、`python inference.py -d ./demos/drivers/obama -i ./demos/examples/1.jpg` で追跡済み動画を使う例を示しています。再学習は、画像を512×512のtensorとしてLMDB化し、GAGAvatar_trackで追跡して `optim.pkl` を作成、`dataset.json` を用意し、`python train.py --config gaga --dataset vfhq` を実行する手順です。

## 変更履歴

- 2026-12-26: 初回登録
