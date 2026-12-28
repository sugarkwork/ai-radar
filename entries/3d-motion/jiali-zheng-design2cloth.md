---
name: "Design2Cloth"
genre: "3d-motion"
url: "https://github.com/jiali-zheng/Design2Cloth"
repo: "jiali-zheng/Design2Cloth"
license: "unknown"
stars: 24
language: "Python"
created: "2024-12-13"
updated: "2025-01-08"
forks: 4
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7928
archived: false
flags: ["unverified"]
risk_notes: "READMEではモデルとデータセットの利用を非商用の研究・教育目的に限定し、商用利用を禁止しています。README記載のUbuntu 22.04、Python 3.8.12、PyTorch 1.12.0／CUDA 11.8.0以外の環境での動作は不明です。生成品質や効果は作者の説明で、独立実測はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137292436565082442"]
fetched_at: "2026-12-28T05:33:09.775050+00:00"
---

# Design2Cloth

## 出来ること

- 2Dの衣服マスクと対応する形状パラメータから3D衣服メッシュを生成する推論スクリプトを提供します。生成メッシュは `./test_output/` に保存されます。

## 目的・背景

- 実在する人物スキャン由来のデータを使った衣服形状・スタイルの生成モデルとして公開されています。READMEによると、2010人のスキャンから2000点超の衣服を構成し、トライプレーン表現とdual-resolution discriminatorでスタイルやしわの詳細をモデル化しています。高品質な生成や既存手法に対する優位性は作者の説明です。

## 依存関係

- READMEの手順では `environment.yml` からConda環境を作成し、`meshudf` の `setup.sh` を実行してMeshUDFをビルド・インストールします。

## 実行条件

- READMEでテスト済みとされる環境はUbuntu 22.04、Python 3.8.12、PyTorch 1.12.0／CUDA 11.8.0です。モデルとデータセットは非商用の研究・教育目的に限ると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`conda env create -f environment.yml`、`conda activate Design2Cloth` を実行します。続いて `cd meshudf`、`source setup.sh` を実行し、プロジェクトのルートに戻って `python inference.py` を実行します。出力先は `./test_output/` です。READMEはサンプルデータと推論スクリプトを提供すると説明しています。

## 変更履歴

- 2026-12-28: 初回登録
