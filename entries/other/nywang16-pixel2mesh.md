---
name: "Pixel2Mesh"
genre: "other"
url: "https://github.com/nywang16/Pixel2Mesh"
repo: "nywang16/Pixel2Mesh"
flags: ["unverified"]
risk_notes: "商用利用について、READMEは研究目的のみとし商用ライセンスは連絡するよう記載する一方、末尾にはApache License 2.0とある。適用条件をREADMEだけでは確定できないため、商用利用前に確認が必要。"
stars: 1775
forks: 306
open_issues: 64
size_kb: 5937
language: "Python"
created: "2018-07-27"
updated: "2021-12-15"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2137481184791679225"]
fetched_at: "2027-01-01T22:48:51.050577+00:00"
---

# Pixel2Mesh

## 出来ること

- 単一のRGB画像から3Dメッシュを生成するTensorFlow実装。READMEのデモ手順では、画像を入力してOBJ形式のメッシュを出力する。

## 目的・背景

- Pixel2Mesh論文（ECCV 2018）の実装として公開されている。研究用途向けとREADMEに記載。

## 依存関係

- README記載の要件はPython 2.7以降、NumPy、scikit-image、TensorFlow 1.0以降、TFLearn。CD/EMDを使う学習・評価では、付属CUDA実装のビルド手順も記載されている。

## 実行条件

- 作者のREADMEではPython 2.7、TensorFlow 1.3.0、TFLearn 0.3.2、CUDA 8.0、Ubuntu 14.04でテストしたと記載。依存関係の導入には手間がかかり、CUDA対応GPUが必要とも説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、README記載の事前学習済みモデルをDataフォルダに展開して、`python demo.py --image Data/examples/plane.png`を実行する。READMEでは出力先を`Data/examples/plane.obj`としている。

## 変更履歴

- 2027-01-02: 初回登録
