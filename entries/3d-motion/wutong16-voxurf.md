---
name: "Voxurf"
genre: "3d-motion"
url: "https://github.com/wutong16/Voxurf"
repo: "wutong16/Voxurf"
stars: 410
forks: 25
open_issues: 22
size_kb: 140
language: "Python"
created: "2023-02-28"
updated: "2024-01-02"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135442751017877839"]
fetched_at: "2026-12-23T07:35:54.018130+00:00"
---

# Voxurf

## 出来ること

- 画像から3D表面を再構成し、メッシュを抽出できる。頂点色の付与や新規視点のレンダリング評価にも対応する。材質・アルベド・照明の推定は対象外。

## 目的・背景

- VoxurfはICLR 2023 Spotlightに採択されたボクセルベースのニューラル表面再構成手法。READMEはDirectVoxGOとNeuSを基にした実装と説明している。

## 依存関係

- PyTorch、torch_scatterを事前に導入し、requirements.txtをインストールする。独自データの前処理にはCOLMAPとrembgが必要。ライセンスは取得情報から確定できない。

## 実行条件

- 作者はCUDA 11.1とPyTorch 1.10.0でテストしたと記載。Windowsでは付属の.batを使い、パス区切りをバックスラッシュに変更する。GPUメモリ要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyTorchとtorch_scatterを導入後、リポジトリを取得し、`pip install -r requirements.txt` を実行する。DTUを使う場合はデータを `data/` に展開し、`bash single_runner.sh configs/dtu_e2e exp 122` で学習する。抽出には `python run.py --config <config_folder>/fine.py -p <workdir> --sdf_mode voxurf_fine --scene <scene> --render_only --mesh_from_sdf` を使う。頂点色が必要なら `--extract_color` を追加する。

## 変更履歴

- 2026-12-23: 初回登録
