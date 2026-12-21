---
name: "MeshXL"
genre: "other"
url: "https://github.com/OpenMeshLab/MeshXL"
repo: "OpenMeshLab/MeshXL"
license: "MIT"
stars: 343
language: "Python"
created: "2024-05-30"
updated: "2025-04-04"
forks: 14
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20452
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2134574537488691283"]
fetched_at: "2026-12-21T03:56:39.896364+00:00"
---

# MeshXL

## 出来ること

- MeshXLは、Neural Coordinate Field（NeurCF）表現を用いて3Dメッシュを生成するモデル群です。READMEは無条件生成と部分メッシュ補完に対応すると説明しています。テキスト条件付き生成については、350Mモデルを使う手順も掲載されています。

## 目的・背景

- 頂点と面からなる順序を持たないメッシュを、一貫した順序の系列として扱い、現代的な言語モデルの手法で生成することを目指しています。

## 依存関係

- READMEには `bash set_env.sh` で環境を構築する手順がありますが、依存パッケージの一覧は確認できません。

## 実行条件

- READMEのサンプル生成は既定で8 GPUを使うと説明されています。テキストからの生成については、少なくとも1 GPUの利用を推奨しています。掲載例では `accelerate launch` と `bf16` を指定しています。GPU機種やメモリ要件はREADMEの該当箇所に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、環境構築として `bash set_env.sh` を実行し、必要な事前学習済み重みを取得して対応する `mesh-xl/` 配下のファイルに配置した後、生成スクリプトを実行する流れです。無条件生成は `bash scripts/sample-125m.sh` など、テキスト条件付き生成は `bash scripts/sample-t2mesh.sh` で開始できます。実行結果と再現性は未確認です。

## 変更履歴

- 2026-12-21: 初回登録
