---
name: "RobotDLSS"
genre: "video-gen"
url: "https://github.com/allenai/RobotDLSS"
repo: "allenai/RobotDLSS"
license: "unknown"
stars: 82
language: "Python"
created: "2026-11-15"
updated: "2026-12-25"
forks: 1
open_issues: 1
commits_30d: 22
commit_cadence: "daily"
commits_90d: 28
size_kb: 183154
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131237541944672289"]
fetched_at: "2026-12-27T20:50:06.238429+00:00"
---

# RobotDLSS

## 出来ること

- シミュレーターのRGB映像と対象シーン・ロボット・物体の参照写真1〜8枚から、シミュレーション映像に画素位置を合わせた写実的なフレームを生成する。深度、インスタンスID、カメラ姿勢は任意入力。全モデルの推論コードと、MuJoCoデータセットを再レンダリングするワークフローを提供する。

## 目的・背景

- シミュレーションで記録したロボット動作を保ったまま、実環境の参照写真に沿った見た目の映像を生成し、ロボット方策の学習データ作成やシミュレーション上での評価に使うことを想定している。これらの用途と性能値はREADMEの説明・報告であり、ここでは独立に検証していない。

## 依存関係

- README記載の導入例はPython 3.12、PyTorch 2.13.0（CUDA 12.9向けビルド）、`.[video]`追加依存。既存のPyTorchは2.6以上なら維持できると記載。mp4出力にはPyAVを含む`video`追加依存が必要で、なしの場合はPNGフレーム出力。初回レンダリング時にRobotDLSS重み約4.8 GBとFLUX.2 [klein] 4Bのtransformer・VAE約8 GBを取得する。

## 実行条件

- READMEの例ではH100で448×256の単一カメラ配信が約12 FPS、L40SまたはH100で512×512の速度比較を掲載。これらはREADMEに記載された条件付きの報告値。通常のレンダリングはCLIまたはPython APIで実行でき、軽量蒸留モデルはフレームごとのストリームAPIを持つ。蒸留モデルは各フレームの深度とカメラ姿勢が必要で、フルモデルより画質が低いと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、Python 3.12の仮想環境を作成。README例ではPyTorch 2.13.0のCUDA 12.9向けビルドを入れ、`uv pip install -e ".[video]"`（pipの場合は`pip install -e ".[video]"`）を実行する。`python -m robotdlss info`で導入を確認し、初回レンダリング時のモデル重み取得後、`robotdlss render examples/lab_clip --out out/lab_clip --speed balanced`で例をレンダリングする。

## 変更履歴

- 2026-12-27: 初回登録
