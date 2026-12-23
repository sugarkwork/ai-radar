---
name: "DeepFace"
genre: "other"
url: "https://github.com/serengil/deepface"
flags: ["unverified"]
risk_notes: "属性推定の精度や属性分類の妥当性は利用対象によって異なる可能性がある。READMEの精度主張は独立検証していない。"
repo: "serengil/deepface"
stars: 23826
forks: 3240
open_issues: 1
size_kb: 59190
language: "Python"
created: "2020-02-08"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134044282961231970"]
fetched_at: "2026-12-23T12:48:54.687994+00:00"
---

# DeepFace

## 出来ること

- 顔画像2枚の照合（verify）、画像群からの人物検索（find）、年齢・性別・感情・人種の属性推定を提供する。作者によれば、DBに登録した埋め込みを使う identify と search も利用できる。

## 目的・背景

- 顔検出、位置合わせ、正規化、特徴表現、照合の処理をまとめ、Pythonから利用できるようにする。複数の顔認識モデルを選択できる。

## 依存関係

- 既定のバックエンドはONNX Runtime。TensorFlowとPyTorchは追加オプションで導入できる。

## 実行条件

- Python環境が必要。READMEによれば、TensorFlowとPyTorchは通常数GB規模の追加容量を要する場合がある。ソース版にはPyPI版に未公開の機能が含まれる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install deepface` を実行する。
2. `from deepface import DeepFace` で読み込む。
3. `result = DeepFace.verify(img1_path="img1.jpg", img2_path="img2.jpg")` を呼び出し、`result["verified"]` を確認する。
4. 画像群を検索する場合は `DeepFace.find(img_path="img1.jpg", db_path="C:/my_db")` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
