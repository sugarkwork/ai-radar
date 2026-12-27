---
name: "Video-to-3D-Mocap Studio"
genre: "3d-motion"
url: "https://github.com/cg960/video-to-3d-mocap"
repo: "cg960/video-to-3d-mocap"
license: "MIT"
stars: 21
language: "Python"
created: "2026-11-04"
updated: "2026-11-04"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 228
archived: false
flags: ["unverified"]
risk_notes: "機能・対応範囲はリポジトリREADMEの記載に基づき、独立した動作確認は未実施。READMEの強い効果表現（例:「彻底告别」「不会出现」）は実測で確認されていないため、保証として扱わない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132022717389930741"]
fetched_at: "2026-12-27T02:37:05.221253+00:00"
---

# Video-to-3D-Mocap Studio

## 出来ること

- READMEでは、動画から複数人物を追跡して3D動作を処理し、人物ごとのFBX、BVH、全員をまとめたFBXおよびBlenderプロジェクト（.blend）を出力すると説明している。Blender用のリターゲットスクリプトも含む。これらの機能と出力はREADME記載の説明であり、独立した動作確認は未実施。

## 目的・背景

- 複数人物が同じ映像に登場する場面の動作を処理し、各人物の動きと同一3D空間内での相対位置をBlender等で扱う用途としてREADMEに紹介されている。

## 依存関係

- READMEの手順ではPython 3.10以降を使い、`requirements.txt`から依存パッケージをインストールする。モデル重みとフロントエンド資材は`python scripts/download_models.py`で取得する。Blender形式の出力にはBlenderのインストールが必要と記載。

## 実行条件

- README記載の対応環境はApple Silicon Mac、NVIDIA CUDAまたはCPU。Blender出力についてはBlender 3.6〜5.xのバッジがある。ProエンジンのSAM 3D Body利用にはHugging Faceでのアクセス申請とログインが必要と説明されている。実行環境での確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの基本手順: リポジトリをcloneし、Python仮想環境を作成・有効化して`pip install -r requirements.txt`を実行。次に`python scripts/download_models.py`でモデル等を取得し、`python app.py`でWeb作業画面を起動する。CLIでは`python cli.py your_video.mp4 -o outputs/my_shot`を実行する。Blenderでのリターゲットは、対象キャラクターのプロジェクトと出力FBXを開き、Scriptingワークスペースで`blender_scripts/retarget_in_blender.py`を実行する手順が記載されている。

## 変更履歴

- 2026-12-27: 初回登録
