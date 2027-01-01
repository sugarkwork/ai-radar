---
name: "HaMeR: Hand Mesh Recovery"
genre: "3d-motion"
url: "https://github.com/geopavlakos/hamer"
repo: "geopavlakos/hamer"
license: "MIT"
stars: 1252
language: "Python"
created: "2023-12-08"
updated: "2026-02-07"
forks: 176
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4006
archived: false
flags: ["unverified"]
risk_notes: "READMEではMANOの右手モデルを別途取得するためにMANOサイトへの登録が必要とされている。配布物の個別利用条件は同サイトで確認すること。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/oimatrixioYT/status/2138272498718228634"]
fetched_at: "2027-01-01T12:49:08.213222+00:00"
---

# HaMeR: Hand Mesh Recovery

## 出来ること

- 画像から手の3D形状・姿勢を復元するHaMeRのコードリポジトリ。READMEは論文「Reconstructing Hands in 3D with Transformers」の実装として紹介し、デモでメッシュ保存を指定できると記載している。

## 目的・背景

- HaMeRの研究コードと、デモ・学習・評価の実行手順を提供する。

## 依存関係

- README記載の導入例はPython 3.10、PyTorch、CUDA 11.7向けPyTorch wheel、HaMeRの依存パッケージ、third-party/ViTPose。学習済みモデルの取得に加え、MANO_RIGHT.pklが必要。

## 実行条件

- READMEにはvenvまたはconda環境での導入例があり、CUDA 11.7向け設定を例示している。Docker Composeによる起動手順も記載。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをrecursive cloneし、Python 3.10環境を作成。READMEのPyTorchと依存関係を導入し、`bash fetch_demo_data.sh`でデモ用データを取得する。MANOサイトで登録して右手モデルを入手し、`_DATA/data/mano/MANO_RIGHT.pkl`に配置後、`python demo.py --img_folder example_data --out_folder demo_out --batch_size=48 --side_view --save_mesh --full_frame`を実行する。

## 変更履歴

- 2027-01-01: 初回登録
