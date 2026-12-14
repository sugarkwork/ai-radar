---
name: "Shap-E"
genre: "3d-motion"
url: "https://github.com/openai/shap-e"
repo: "openai/shap-e"
license: "MIT"
stars: 12280
language: "Python"
created: "2023-04-19"
updated: "2024-06-22"
forks: 1077
open_issues: 110
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11987
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順や生成例は、この精査では実機での動作・再現性を確認していない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/seeconvm/status/2132098269362741530"]
fetched_at: "2026-12-14T10:52:51.210247+00:00"
---

# Shap-E

## 出来ること

- 公式READMEは、テキスト条件付きモデルによる3Dモデル生成を紹介し、テキストから生成したサンプルを掲載している。画像条件付き生成や、3Dモデルのエンコードと再描画を行う例も案内している。

## 目的・背景

- READMEによると、このリポジトリは「Shap-E: Generating Conditional 3D Implicit Functions」の公式コードとモデルのリリース。

## 依存関係

- READMEには依存パッケージ一覧の記載はない。`encode_model.ipynb` の実行にはBlender 3.3.1以上が必要で、Blender実行ファイルのパスを環境変数 `BLENDER_PATH` に設定する。

## 実行条件

- READMEの導入手順は `pip install -e .`。サンプルは `shap_e/examples/` の各Notebookを参照する。Blenderが必要と明記されているのは `encode_model.ipynb`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得する。
2. リポジトリ内で `pip install -e .` を実行する。
3. テキストからの生成は `shap_e/examples/sample_text_to_3d.ipynb`、画像からの生成は `shap_e/examples/sample_image_to_3d.ipynb` を参照する。モデルのエンコード例にはBlender 3.3.1以上を用意し、`BLENDER_PATH` を設定して `shap_e/examples/encode_model.ipynb` を参照する。

## 変更履歴

- 2026-12-14: 初回登録
