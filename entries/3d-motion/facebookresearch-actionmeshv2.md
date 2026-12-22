---
name: "ActionMeshV2"
genre: "3d-motion"
url: "https://github.com/facebookresearch/actionmeshv2"
repo: "facebookresearch/actionmeshv2"
license: "unknown"
stars: 108
language: "Python"
created: "2026-12-15"
updated: "2026-12-21"
forks: 17
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 20694
archived: false
flags: ["unverified"]
risk_notes: "READMEではモデル重みの配布元は案内されていますが、重みや出力のライセンス条件は確認できません。利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2135024902835232868"]
fetched_at: "2026-12-21T21:48:55.553317+00:00"
---

# ActionMeshV2

## 出来ること

- 動画からメッシュまたは3D Gaussianのアニメーションを生成できます。動画と既存の3Dアセットを入力して、動画に合わせてそのアセットをアニメーションさせる使い方もREADMEに示されています。

## 目的・背景

- READMEでは、長さを問わない動画から4D（時間変化を含む3Dアセット）を生成する手法として説明されています。

## 依存関係

- README記載の導入手順は、リポジトリのsubmodule、requirements.txt、editable installに加えて、disoとgsplatをインストールします。重みは初回利用時にHugging Faceから取得されます。

## 実行条件

- NVIDIA GPUと、利用するCUDAに対応したtorchvisionを含むPyTorch 2.4以上が必要です。入力は16フレーム以上の動画またはフレームフォルダです。既存アセットを使う場合はGLB/OBJメッシュまたはPLY形式の3D Gaussianで、動画の最初のフレームに合ったポーズとY-up軸が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneしてsubmoduleを初期化し、requirements.txt、editable package、diso、gsplatを順にインストールします。その後、動画からの生成は `python inference/video_to_4d.py --input assets/alien --output output/alien`、動画とメッシュからの生成は `python inference/video_to_4d.py --input assets/kangaroo --asset assets/kangaroo.glb --output output/kangaroo` で実行します。VRAMが少ないGPUでは `--low_vram` を追加できますが、READMEは処理が遅くなると説明しています。

## 変更履歴

- 2026-12-22: 初回登録
