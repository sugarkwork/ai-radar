---
name: "FAB: Fast and Accurate Body Estimation"
genre: "3d-motion"
url: "https://github.com/noahcao/FAB"
repo: "noahcao/FAB"
license: "Apache-2.0"
stars: 194
language: "Python"
created: "2026-11-18"
updated: "2026-11-29"
forks: 16
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 6
size_kb: 12659
archived: false
flags: ["unverified"]
risk_notes: "コードはApache 2.0と記載されていますが、重みは研究・非商用利用のみで、SAM、DINOv3、検出器の上流条件も適用されます。README記載の性能値は著者のベンチマークであり、独立実測ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124163425605489091"]
fetched_at: "2026-12-26T15:21:00.848650+00:00"
---

# FAB: Fast and Accurate Body Estimation

## 出来ること

- 画像内の人物ごとに2D/3Dキーポイントと密な身体表面点を予測し、SMPLをフィットします。動画からはフレームごとの人物出力、接触推定、ワールド空間の動作とシーンメッシュを生成し、Unitree G1へのリターゲットにも対応するとREADMEに記載されています。FAB-Lの速度はRTX 4070 Ti SUPERで39.2 fpsとREADMEに記載されています（著者ベンチマーク）。

## 目的・背景

- 人物の身体形状・動作推定を画像・動画から行い、カメラ空間やワールド空間の出力、ロボット向けリターゲットに利用するためのプロジェクトです。

## 依存関係

- README記載の導入条件はPython 3.10以上、PyTorch 2.4以上です。重みのほか、SAM 3D Bodyの設定・MHRモデル、SMPL、G1の記述データを別途取得する手順があります。SAMのHugging Face利用規約への同意と認証が必要と記載されています。

## 実行条件

- CUDAが必要なコマンドとfast=TrueにはCUDAが必要です。Python APIのFABPredictorはdevice="cpu", fast=Falseでも動作するとREADMEにありますが、低速との説明です。ワールド処理ではカメラから約8 m以内の静的でテクスチャのある周辺環境が必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、Python仮想環境を作成、PyTorchと `pip install -e ".[retarget,world]"` を導入した後、指定された重み・外部モデル類を取得する流れです。実行例は `fab-video assets/demo/dancer_street.mp4 -o output/dancer.mp4`、ワールド出力は `fab-world assets/demo/steps_up.mp4 --out output/world` です。

## 変更履歴

- 2026-12-26: 初回登録
