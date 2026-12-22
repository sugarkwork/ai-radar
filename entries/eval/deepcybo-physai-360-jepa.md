---
name: "360°-JEPA"
genre: "eval"
url: "https://github.com/DeepCybo-PhysAI/360-JEPA"
repo: "DeepCybo-PhysAI/360-JEPA"
license: "MIT"
stars: 1260
language: "Python"
created: "2026-12-11"
updated: "2026-12-21"
forks: 215
open_issues: 9
commits_30d: 43
commit_cadence: "daily"
commits_90d: 43
size_kb: 43974
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・効果はプロジェクト作者の報告であり、独立検証ではない。学習・評価手順の実用性と再現性も未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2134157949673329131"]
fetched_at: "2026-12-22T12:19:07.091789+00:00"
---

# 360°-JEPA

## 出来ること

- パノラマ画像で事前学習済みエンコーダを適応し、下流タスク用の密な特徴を抽出する。READMEでは、studentの特徴エンコーダを固定して下流タスクに利用し、teacherとpredictorは推論時に不要と説明している。

## 目的・背景

- カメラを傾けたパノラマでは、同じ物理方向の画素位置や形状が変わる。360°-JEPAは異なる回転ビュー間で同じ視線方向の表現を予測する学習信号を使う。studentは256×512のマスク済み回転パノラマ、momentum teacherは384×768の全景を入力し、既知のカメラ回転からパッチを対応付ける。

## 依存関係

- README抜粋には依存パッケージの一覧が含まれていない。

## 実行条件

- READMEではstudent入力を256×512、teacher入力を384×768と記載。具体的なハードウェア、必要GPUメモリ、完全な環境構築条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、事前学習済みモデルで特徴抽出する場合は「Feature Extraction」、パノラマでエンコーダを学習する場合は「Training」、ベンチマークを実行する場合は「Evaluation」の各手順を参照する。入力の回転対応付けには既知のカメラ回転を使い、下流タスクではstudent encoderを利用する。

## 変更履歴

- 2026-12-22: 初回登録
