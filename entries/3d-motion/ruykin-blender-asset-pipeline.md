---
name: "Blender Game Asset Pipeline"
genre: "3d-motion"
url: "https://github.com/ruykin/blender-asset-pipeline"
repo: "ruykin/blender-asset-pipeline"
license: "MIT"
stars: 2
language: "Python"
created: "2026-08-14"
updated: "2026-08-14"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 99294
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2138689642635710525"]
fetched_at: "2027-01-01T07:31:39.408074+00:00"
---

# Blender Game Asset Pipeline

## 出来ること

- Blender上でローポリ形状を生成し、ベースカラー・タンジェント法線・AO/roughness/metallicを格納したORMテクスチャ、LOD0〜LOD2、GLB、作業用.blend、プレビュー画像を出力する構成。READMEには木箱、樽、壁キット、クリケット用品の生成例が掲載されています。

## 目的・背景

- 生成器スクリプトを編集・レビュー・再実行できる素材制作のソースとして扱い、コーディングエージェントが新しい素材用ジェネレーターを作るワークフローを示しています。READMEは、実行後にレンダー画像を確認して反復する手順を案内しています。

## 依存関係

- README記載ではBlender 4.2以降が必要で、Blender付属のPythonとnumpyを使用し、追加依存関係はありません。

## 実行条件

- READMEではBlender 5.2 LTSでテストしたと記載。macOS、Linux、Windows向けに、Blenderをバックグラウンド起動して `-P` で生成スクリプトを実行する例があります。必要なBlender版は4.2以降とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してディレクトリへ移動し、Blenderの実行ファイルで `blender -b -P src/gen_crate_wood.py` などの生成スクリプトを実行します。出力先は `export/glb/`、`export/textures/`、`renders/`、`blend/`。READMEは生成後にプレビューPNGを確認するよう案内しています。

## 変更履歴

- 2027-01-01: 初回登録
