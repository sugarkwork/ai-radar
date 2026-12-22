---
name: "NeRFactor"
genre: "3d-motion"
url: "https://github.com/google/nerfactor"
flags: ["unverified"]
risk_notes: "READMEはGoogleの公式サポート対象外と明記。詳細な実行手順と依存バージョンは参照先ファイルの確認が必要。"
repo: "google/nerfactor"
stars: 451
forks: 57
open_issues: 6
size_kb: 41488
language: "Python"
created: "2021-02-04"
updated: "2023-04-30"
archived: true
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134755722277613616"]
fetched_at: "2026-12-21T07:34:13.801799+00:00"
---

# NeRFactor

## 出来ること

- 未知の照明下で形状と反射特性を分離するNeRFactorの著者実装。公開済みの事前学習モデルを利用でき、自前の合成データ生成や実撮影データの処理への導線もある。

## 目的・背景

- SIGGRAPH Asia 2021発表研究のコード。形状と反射特性を未知の照明から分離することを目的とする。READMEには評価用の4系列と検証・テストビューの指定も掲載されている。

## 依存関係

- Conda環境を使用する。TensorFlow、cuDNN、CUDAのバージョンはenvironment.ymlを参照。IPythonはデバッグ時のIPython.embed()用。

## 実行条件

- READMEではCondaによる環境構築を指定。OSや必要GPUメモリは添付READMEでは不明。データと事前学習モデルはプロジェクトページを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/google/nerfactor.git`
2. `cd nerfactor`
3. `conda env create -f environment.yml`
4. `conda activate nerfactor`
5. データ取得はプロジェクトページのDownloads、自前データの準備は`data_gen/`、実行は`nerfactor/`の案内を参照。

## 変更履歴

- 2026-12-22: 初回登録
