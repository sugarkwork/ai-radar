---
name: "GFPGAN"
genre: "image-gen"
url: "https://github.com/TencentARC/GFPGAN"
repo: "TencentARC/GFPGAN"
license: "unknown"
stars: 37728
language: "Python"
created: "2021-03-19"
updated: "2024-07-26"
forks: 6283
open_issues: 406
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5467
archived: false
flags: ["unverified"]
risk_notes: "効果の説明はリポジトリ作者の記述であり、独立した実測結果ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:06:00.183579+00:00"
---

# GFPGAN

## 出来ること

- 公式READMEは、事前学習済み顔GANの事前情報を利用して、実世界の劣化した顔画像を復元することを目的とするアルゴリズムと説明している。また、Real-ESRGANを導入すると背景など非顔領域も強調できるとしている。これらは作者の説明で、独立した性能検証ではない。

## 目的・背景

- READMEに掲載された論文は、Generative Facial Priorを用いた実世界のブラインド顔画像復元を扱う。

## 依存関係

- README記載の条件はPython 3.7以上、PyTorch 1.7以上。BasicSR、facexlib、requirements.txtの依存パッケージを導入してsetup.pyをdevelop実行する。背景の強調にReal-ESRGANを使う場合はrealesrganも導入する。NVIDIA GPU、CUDA、Linuxはオプションとして記載されている。

## 実行条件

- READMEの推論例はGFPGAN v1.3を使用し、事前学習モデルをexperiments/pretrained_modelsへ取得してから、inference_gfpgan.pyに入力画像またはフォルダ、出力先、モデル版、拡大率を指定する。例では入力inputs/whole_imgs、出力results、版1.3、拡大率2。モデルファイルの取得と推論手順はREADME記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に従い、リポジトリをcloneし、BasicSR、facexlib、requirements.txt記載の依存関係を導入してpython setup.py developを実行する。GFPGANv1.3.pthをexperiments/pretrained_modelsへ取得し、python inference_gfpgan.py -i inputs/whole_imgs -o results -v 1.3 -s 2 を実行する。

## 変更履歴

- 2026-12-16: 初回登録
