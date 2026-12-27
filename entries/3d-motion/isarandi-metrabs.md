---
name: "MeTRAbs Absolute 3D Human Pose Estimator"
genre: "3d-motion"
url: "https://github.com/isarandi/metrabs"
repo: "isarandi/metrabs"
license: "MIT"
stars: 603
language: "Python"
created: "2020-08-22"
updated: "2024-04-22"
forks: 86
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6023
archived: false
flags: ["unverified"]
risk_notes: "READMEでは公開モデルは学習データセットのライセンスにより非商用利用のみとされています。推論コードのMITライセンスとは別の条件です。READMEに記載された実行例の現行環境での再現性は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137148996363727091"]
fetched_at: "2026-12-27T16:32:49.167237+00:00"
---

# MeTRAbs Absolute 3D Human Pose Estimator

## 出来ること

- RGB画像から人物の2D・3D姿勢を推定するコードと、推論用のTensorFlow SavedModelを提供します。READMEによると、スケルトン形式にCOCO、SMPL、H36Mなどを指定でき、カメラ較正を与えると3Dワールド座標で姿勢を返します。バッチ画像推論、動画デモ、複数バックボーンも記載されています。

## 目的・背景

- 3D人間姿勢推定に関する研究論文のコードを公開するリポジトリです。READMEは、初期版の論文と、複数データセット・スケルトン形式間の変換を扱うWACV 2023論文を関連研究として挙げています。

## 依存関係

- READMEのTensorFlow推論例はTensorFlowとTensorFlow Hubをimportします。SavedModelはこのコードベースを依存関係にせず利用できると説明されています。実験的なPyTorch版も案内されていますが、README内に全依存パッケージの一覧はありません。

## 実行条件

- READMEにはPythonからTensorFlow Hubでモデルを読み込み、画像をデコードしてdetect_posesを呼ぶ例があります。モデルは非商用目的に限るとREADMEに明記されています。PyTorch版についてはモデルアーカイブを展開してdemo_imageを実行する例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TensorFlow例では、TensorFlowとTensorFlow Hubをimportし、`tfhub.load('https://bit.ly/metrabs_l')`でモデルを読み込みます。画像をデコードして`model.detect_poses(image)`を呼び、`boxes`、`poses2d`、`poses3d`を参照します。

## 変更履歴

- 2026-12-27: 初回登録
