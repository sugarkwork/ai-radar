---
name: "VisionBlender"
genre: "other"
url: "https://github.com/Cartucho/vision_blender"
repo: "Cartucho/vision_blender"
license: "Apache-2.0"
stars: 530
language: "Python"
created: "2019-12-03"
updated: "2025-05-30"
forks: 28
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1465
archived: false
flags: ["unverified"]
risk_notes: "READMEに対応するBlenderのバージョンは記載されていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/menrva33/status/2133129338614616170"]
fetched_at: "2026-12-26T07:18:14.922868+00:00"
---

# VisionBlender

## 出来ること

- BlenderにUIを追加し、単眼・ステレオ動画シーケンスと、深度・視差・セグメンテーションマスク・表面法線・オプティカルフロー・物体姿勢・カメラパラメータの正解データを生成する。READMEでは、セグメンテーションマスクとオプティカルフローにはCyclesを使い、それ以外は既定のEeveeを使う手順を説明している。

## 目的・背景

- コンピュータビジョン用途の合成データセットをBlenderで作成するためのツール。READMEには、ロボット手術向けコンピュータビジョンデータセット生成に関する論文への案内がある。

## 依存関係

- READMEに外部依存関係の記載はありません。

## 実行条件

- Blenderのアドオンとしてインストールし、有効化して使用する。対応BlenderバージョンはREADMEに記載されていない。正解データの距離単位はメートルと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderの「Edit > Preferences > Add-on」から `addon_ground_truth_generation.py` をインストールして有効化する。
2. 必要に応じてレンダーエンジンを選択する。セグメンテーションマスクまたはオプティカルフローを使う場合はCyclesを選ぶ。
3. セグメンテーション対象の各オブジェクトに、Object Properties > Relations > Pass Indexで0以外の値を設定する。オプティカルフローにはカメラまたはオブジェクトのアニメーションが必要。
4. Output Propertiesで保存先を設定し、VisionBlender UIで生成するマップを選んでレンダーする。
5. 出力された `.npz` ファイルからNumPy配列を読み込む。

## 変更履歴

- 2026-12-26: 初回登録
