---
name: "RigAnything"
genre: "3d-motion"
url: "https://github.com/Isabella98Liu/RigAnything"
repo: "Isabella98Liu/RigAnything"
license: "unknown"
stars: 179
language: "Python"
created: "2025-10-18"
updated: "2025-10-23"
forks: 15
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4528
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順は独立に実行・再現確認していない。ライセンスはGitHub APIでunknownとされ、READMEにも記載がないため未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:37:16.089360+00:00"
---

# RigAnything

## 出来ること

- READMEは、固定テンプレートを使わず多様な3Dアセットのスケルトンとスキニングを予測し、`.glb`または`.obj`のメッシュからリギング済みGLBを出力する推論スクリプトを提供すると説明している。OBJはテクスチャなしで内部的にGLBへ変換される。機能の説明はREADMEに基づくもので、独立した性能評価ではない。

## 目的・背景

- 多様な3Dアセットを固定テンプレートなしでリギングする研究・実装としてREADMEに記載されている。READMEはSIGGRAPH TOG 2025の論文を関連資料として挙げている。

## 依存関係

- READMEの手順ではPython 3.11のConda環境、環境に合わせたPyTorch、`requirements.txt`記載の依存パッケージを使う。スクリプトはBlenderのPython API（`bpy`）を読み込む。Linuxでは`open3d`/`pymeshlab`がシステムのGLライブラリを必要とする場合があるとREADMEに記載されている。

## 実行条件

- READMEはCUDAまたはCPU環境に応じたPyTorchの導入を案内し、GPU推論では最初のCUDAデバイス（`cuda:0`）を使うとしている。ヘッドレス環境では`bpy`やOpenGL/GLXに関するシステムライブラリ・オフスクリーン環境が必要になる場合がある。GPUメモリや実行環境ごとの動作条件は環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1. Python 3.11のConda環境を作成して有効化する。2. 環境に合うPyTorchを導入し、`pip install -r requirements.txt`を実行する。3. `hf download Isabellaliu/RigAnything --local-dir ckpt/`でチェックポイントを取得する。4. `sh scripts/inference.sh <path_to_mesh.(glb|obj)> <simplify_flag: 0|1> <target_face_count>`を実行する。READMEの例は`sh scripts/inference.sh data_examples/spyro_the_dragon.glb 1 8192`。出力は`outputs/<asset_name>/`以下に保存されると説明されている。

## 変更履歴

- 2026-12-07: 初回登録
