---
name: "AlphaPose"
genre: "other"
url: "https://github.com/MVIG-SJTU/AlphaPose"
repo: "MVIG-SJTU/AlphaPose"
license: "unknown"
stars: 8644
language: "Python"
created: "2018-01-17"
updated: "2024-05-13"
forks: 2012
open_issues: 304
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 121674
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報でunknown。READMEには依存関係の具体的な一覧がなく、実行条件の詳細はINSTALL.md等の確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135510700839813228"]
fetched_at: "2026-12-23T06:49:59.226713+00:00"
---

# AlphaPose

## 出来ること

- 公式READMEによると、AlphaPoseは動画内の複数人の姿勢を推定し、Pose Flowでフレーム間の人物姿勢を対応付ける。モデルには身体キーポイントのほか、全身構成の顔・手・足のキーポイントがあると説明されている。README掲載の精度値はプロジェクト側の報告であり、ここでは独立検証済みの結果として扱わない。

## 目的・背景

- 複数人が映る画像・動画で人物ごとの姿勢を推定し、フレームをまたいで追跡するためのプロジェクト。READMEは、人物領域を扱うRegional Multi-person Pose Estimationと、オンライン姿勢トラッカーPose Flowを説明している。

## 依存関係

- 添付されたREADME本文には依存パッケージの一覧がない。

## 実行条件

- READMEにはLinuxとWindowsの両方をサポートするとある。詳細なインストール条件はdocs/INSTALL.mdを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 動画推論の例: `./scripts/inference.sh ${CONFIG} ${CHECKPOINT} ${VIDEO_NAME}`。出力先 `${OUTPUT_DIR}` は任意。READMEにはFastPoseの例として `./scripts/inference.sh configs/coco/resnet/256x192_res50_lr1e-3_1x.yaml pretrained_models/fast_res50_256x192.pth ${VIDEO_NAME}` も掲載されている。設定とチェックポイントの選択肢はREADMEから案内されるMODEL_ZOO.mdを参照。

## 変更履歴

- 2026-12-23: 初回登録
