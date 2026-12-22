---
name: "GeoWizard"
genre: "3d-motion"
url: "https://github.com/fuxiao0719/GeoWizard"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。README記載の性能や改善効果は作者の報告。 GitHub APIでライセンスを確認できていません。"
repo: "fuxiao0719/GeoWizard"
stars: 943
forks: 40
open_issues: 7
size_kb: 75221
language: "Python"
created: "2024-03-16"
updated: "2024-12-07"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134136647885176873"]
fetched_at: "2026-12-22T13:59:42.770697+00:00"
---

# GeoWizard

## 出来ること

- 単画像から深度マップと表面法線を推定する。READMEではV2の推論と、BiNIによる3D復元手順も紹介している。

## 目的・背景

- ECCV 2024の研究プロジェクト。作者はV2でテキスト埋め込みを導入し、一部画像でより立体的な法線マップを生成できると説明している。

## 依存関係

- READMEではConda環境のPython 3.9とrequirements.txtのパッケージを使用する。

## 実行条件

- 作者のテスト環境はUbuntu 22.04、Python 3.9.18、CUDA 11.8。推論のdomainはindoor、outdoor、objectから選ぶ。objectは背景のない物体向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Conda環境を作成してrequirements.txtをインストールする。READMEの手順に従ってgeowizardディレクトリへ移動し、画像をinput/exampleに配置する。V2の実行例は `python run_infer_v2.py --input_dir input/example --output_dir output --ensemble_size 3 --denoise_steps 10 --seed 0 --domain indoor`。

## 変更履歴

- 2026-12-22: 初回登録
