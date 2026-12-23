---
name: "BYORig"
genre: "3d-motion"
url: "https://github.com/aigengame/BYORig"
repo: "aigengame/BYORig"
stars: 15
forks: 2
open_issues: 2
size_kb: 12139
language: "Python"
created: "2026-12-05"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 31
commits_90d: 31
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133887499558944842"]
fetched_at: "2026-12-23T11:48:32.449325+00:00"
---

# BYORig

## 出来ること

- READMEによると、多視点画像を正規化し、ComfyUIを利用した3D生成、Blenderでのリトポロジー・UV展開・PBRベイク、リグ構築、glTF出力を段階的に処理する。二足・四足向けの手続き型リグ生成と品質検査を備える。四足では蹄や個別の多趾クロウはv0.2の対象外。

## 目的・背景

- ゲーム用3Dアセット制作の各工程をファイル契約で分離し、形状・テクスチャ・リグを扱うパイプライン。後段のモーション処理向けにrig_profile.jsonを出力する設計。

## 依存関係

- 画像前処理はPillowとNumPy。標準の3D生成構成はComfyUIのPixal3D Multi-View、TRELLIS.2、BiRefNet。後段ではBlender Pythonを使用する。

## 実行条件

- READMEの対象環境はPython 3.10–3.12、Blender 5.2 LTS+。標準生成構成ではBF16に36 GB以上、INT8 ConvRotに24 GBのGPUメモリを想定すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- docs/IMAGEGEN_GUIDE.mdに従い多視点画像を用意し、scripts/local/prepare_views.pyで正規化する。configs/manifests/のJSONを使ってscripts/colab/run_multiview_3d.pyで生成し、scripts/local/audit_raw_glbs.pyで検査する。その後、READMEのStage 4–5に沿ってメッシュ処理とリグ構築を進める。添付範囲には完全な実行コマンドの記載がない。

## 変更履歴

- 2026-12-23: 初回登録
