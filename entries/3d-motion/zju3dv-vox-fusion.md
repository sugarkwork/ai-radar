---
name: "Vox-Fusion"
genre: "3d-motion"
url: "https://github.com/zju3dv/Vox-Fusion"
repo: "zju3dv/Vox-Fusion"
flags: ["unverified"]
risk_notes: "READMEは評価スクリプトのバグを訂正し、論文の表1・3の姿勢精度に影響したと説明している。README記載のベンチマーク値は著者による報告で、独立実測ではない。GUIは開発中と記載されている。 GitHub APIでライセンスを確認できていません。"
stars: 281
forks: 24
open_issues: 10
size_kb: 5831
language: "Python"
created: "2022-08-20"
updated: "2025-02-24"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138160660009660502"]
fetched_at: "2026-12-30T12:36:25.825899+00:00"
---

# Vox-Fusion

## 出来ること

- RGB-Dデータセットを入力にして、密なトラッキングとボクセルベースのニューラル暗黙表現によるマッピングを実行する研究実装。READMEではReplicaのデモとTUM-RGBDの結果を掲載している。結果は著者の報告であり、独立実測ではない。

## 目的・背景

- ISMAR 2022発表の「Vox-Fusion: Dense Tracking and Mapping with Voxel-based Neural Implicit Representation」。READMEによると、評価スクリプトのバグを修正して再評価し、更新した結果と設定を公開した。

## 依存関係

- PyTorch 1.10以上をハードウェア環境に合わせて先に導入し、`pip install -r requirements.txt` またはcondaで依存ライブラリを導入する。続けて `sh install.sh` を実行し、ビルドした追加PyTorchモジュールのライブラリ名を `mapping.py` に設定する。

## 実行条件

- READMEのデモ例はReplicaデータセット用。設定ファイル `configs/replica/room_0.yaml` の `data_path` を実際のデータセットの場所に変更して実行する。独自RGB-Dデータセットでは設定とデータローダーを適応し、適切なフォルダーに配置する。READMEはデータローダーに `get_init_pose` 関数を実装するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PyTorch 1.10以上とrequirementsの依存ライブラリを導入する。2. `sh install.sh` で追加モジュールをビルドし、`mapping.py` のライブラリ指定をビルド結果に合わせる。3. `configs/replica/room_0.yaml` の `data_path` を設定する。4. `python demo/run.py configs/replica/room_0.yaml` を実行する。READMEでは実行状況の目安として進捗バーを案内し、GUIは開発中としている。

## 変更履歴

- 2026-12-30: 初回登録
