---
name: "InstantMesh"
genre: "3d-motion"
url: "https://github.com/TencentARC/InstantMesh"
repo: "TencentARC/InstantMesh"
stars: 4638
forks: 517
open_issues: 123
size_kb: 34356
language: "Python"
created: "2024-04-10"
updated: "2025-01-03"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
risk_notes: ""
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:35:11.124804+00:00"
---

# InstantMesh

## 出来ること

- 公式READMEは、単一画像から3Dメッシュを生成する公式実装と説明している。既定では頂点カラー付きOBJを出力し、`--export_texmap` を指定するとテクスチャマップ付きメッシュを出力する。READMEはゲーム向けのリギングや、生成物がゲームでそのまま利用できることまでは説明していない。

## 目的・背景

- READMEによると、InstantMeshはLRM/Instant3Dアーキテクチャに基づく、効率的な単一画像からの3Dメッシュ生成フレームワーク。

## 依存関係

- READMEはPython 3.10以上、PyTorch 2.1.0以上、CUDA 12.1以上を推奨している。セットアップ例ではNinja、PyTorch関連パッケージ、xformers、requirements.txtのインストールを案内している。

## 実行条件

- READMEのローカルデモ手順は `python app.py`。コマンドラインでは設定YAMLと入力画像を指定して `python run.py configs/instant-mesh-large.yaml examples/hatsune_miku.png --save_video` を実行する。画像にアルファマスクがある場合は `--no_rembg` を指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従って依存関係をセットアップし、`python run.py configs/instant-mesh-large.yaml examples/hatsune_miku.png --save_video` を実行する。モデルは推論スクリプトが自動ダウンロードする。別のモデル variant は `configs` 内の別YAMLで指定できる。

## 変更履歴

- 2026-12-07: 初回登録
