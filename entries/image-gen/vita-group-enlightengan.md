---
name: "EnlightenGAN"
genre: "image-gen"
url: "https://github.com/VITA-Group/EnlightenGAN"
repo: "VITA-Group/EnlightenGAN"
license: "unknown"
stars: 1100
language: "Python"
created: "2019-06-16"
updated: "2024-04-25"
forks: 209
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 18290
archived: false
flags: ["unverified"]
risk_notes: "READMEからライセンスを確認できず、ライセンス条件は不明です。README記載の手順や効果は独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:46:04.866516+00:00"
---

# EnlightenGAN

## 出来ること

- 公式READMEは、ペア画像による教師なしで低照度画像を補正する手法として紹介しています。READMEには代表的な結果画像へのリンクがありますが、ここでは効果を独立検証していません。

## 目的・背景

- READMEの題名は「Deep Light Enhancement without Paired Supervision」です。掲載された論文情報では、2021年のIEEE Transactions on Image Processing論文として引用されています。

## 依存関係

- READMEは`requirement.txt`からのインストールと、VGG事前学習モデルの`model`ディレクトリへの配置を案内しています。具体的なパッケージ一覧は添付READMEに記載されていません。

## 実行条件

- READMEはPython 3.5を記載し、学習には1080 Ti GPUを少なくとも3基用意するかバッチサイズを変更するよう案内しています。学習時は可視化用にvisdom.serverを起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 推論する場合は、README記載の事前学習モデルを`./checkpoints/enlightening`に置き、`../test_dataset/testA`と`../test_dataset/testB`を作成します。処理対象画像を`testA`に入れ、`testB`にも画像を1枚置いてから、`python scripts/script.py --predict`を実行します。

## 変更履歴

- 2026-12-22: 初回登録
