---
name: "Material Palette"
genre: "image-gen"
url: "https://github.com/astra-vision/MaterialPalette"
repo: "astra-vision/MaterialPalette"
stars: 290
forks: 15
open_issues: 2
size_kb: 531653
language: "Python"
created: "2023-10-01"
updated: "2025-05-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134846323849679273"]
fetched_at: "2026-12-21T07:25:10.766940+00:00"
---

# Material Palette

## 出来ること

- 画像と領域マスクからテクスチャ概念を学習し、テクスチャ画像を生成する。分解モデルでアルベド、法線、粗さのSVBRDFマップを得る。READMEでは複数解像度の生成例と事前学習済みLoRAを提供している。

## 目的・背景

- CVPR 2024の研究実装。実世界の写真を参照して、素材の見た目を再利用できるマップに変換することを目的とする。

## 依存関係

- READMEのテスト環境はPython 3.10.8、PyTorch 1.13、diffusers 0.19.3、peft 0.5、PyTorch Lightning 1.8.3。環境構築にはCondaを使用する。

## 実行条件

- 概念抽出には入力画像と領域マスクが必要。分解には別途事前学習済みモデルを取得する。READMEではテクスチャ抽出のみの場合、この分解モデルは不要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/astra-vision/MaterialPalette.git` で取得し、リポジトリ内で `conda env create --verbose -f deps.yml`、`conda activate matpal` を実行する。生成だけ試す場合はREADMEのblue_tiles.zipを取得して展開し、`python concept/infer.py path/to/LoRA/checkpoint` に展開したチェックポイントのパスを指定する。分解を行う場合はREADME記載のmodel.tar.gzも取得する。

## 変更履歴

- 2026-12-22: 初回登録
