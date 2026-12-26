---
name: "3DGS Render for Blender"
genre: "other"
url: "https://github.com/Kiri-Innovation/3dgs-render-blender-addon"
repo: "Kiri-Innovation/3dgs-render-blender-addon"
license: "GPL-2.0"
stars: 1299
language: "Python"
created: "2024-09-27"
updated: "2026-11-11"
forks: 70
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 62771
archived: false
flags: ["unverified"]
risk_notes: "対応するBlenderバージョンや既知の問題はリリースごとに異なり、READMEはGitHub Releasesの記載を参照するよう案内しています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/menrva33/status/2133129338614616170"]
fetched_at: "2026-12-26T07:18:05.447387+00:00"
---

# 3DGS Render for Blender

## 出来ること

- 3D Gaussian Splatting（3DGS）の`.ply`をBlenderに読み込み、選択・モディファイア・クロップ・色調整などで編集し、Blenderのシーン要素と合成して描画できます。編集用メッシュベースのモードと描画向けのモードがあり、編集した3DGSやアニメーション付き`.ply`シーケンスの書き出し、対応するメッシュデータからの3DGS変換も案内されています。影プロキシ、プロキシを使ったアニメーション、ライティング情報のベイクは実験的機能と説明されています。

## 目的・背景

- Blender上で3DGSコンテンツを扱うためのツールです。READMEによるとKIRI Engineが作成し、現在はコミュニティ主導の保守へ移行中です。

## 依存関係

- READMEには個別の依存パッケージ一覧は記載されていません。

## 実行条件

- BlenderのバージョンとOSに合うリリースを選ぶ手順が示されています。対応バージョンや既知の問題は、利用するリリースの説明を確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからBlenderのバージョンとOSに合うアドオン`.zip`を取得し、展開せずにBlenderの「Edit → Preferences → Get Extensions → Install from Disk」からインストールします。3D ViewportでNパネルの「3DGS Render」を開き、EditモードでImportメニューから対応する`.ply`を読み込みます。READMEは、リリースによって名称・操作・利用可能な機能が異なる場合があるとしています。

## 変更履歴

- 2026-12-26: 初回登録
